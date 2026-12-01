# 12 — Aviso de agenda fechada (recesso, férias, migração)

> TO-BE · Contrato v1, **revisão aditiva** (o header de versão continua `1`, ver C8) · ver [README](README.md)
> **Escrito em:** 2026-12-01 · **Origem:** pedido da Deborah para dezembro (agenda reservada às clientes da casa; o
> atendente precisa dizer às clientes novas que a agenda reabre em janeiro, depois do recesso). Hoje isso só se faz
> com texto livre em `instrucoes_atendimento`, que briga com o bloco fixo do modo triagem do sola-agens ("a equipe
> vai confirmar pessoalmente"). Paliativo de dezembro: `SolaSoftware/clientes/deborah/recesso-dezembro-2026-12-01.sql`.
> **Depende de:** [11-agenda-visivel.md](11-agenda-visivel.md) no ar (Eliza 1.4.0) e do modo triagem do sola-agens
> (PR sergioguimas/sola-agens#6, na main, ainda sem versão lançada).
> **Zod tocados:** `autoatendimento/contexto.ts`
> **Migration:** `supabase/migrations/20261201120000_organization_settings_agenda_fechada.sql` (**não aplicada**; DDL
> na §1)
> **Repos:** Eliza (§1–§7) e sola-agens (§8)

## Para quem executa

Mesmas regras do [README](README.md#para-quem-executa): os `.md` dizem **o que** e **por quê**; os Zod são a forma
exata. Onde este arquivo der um valor fechado, use o valor. Se o código contradisser uma premissa daqui, o código
vence: pare, registre e siga o que é correto. Não aplique migration nem rode SQL de escrita no Supabase: o banco é o
de produção. Crie o arquivo da migration; quem aplica é o Sérgio.

## Resumo

| # | Mudança | Por quê |
|---|---|---|
| 1 | `organization_settings` ganha `agenda_reabre_em` (data), `agenda_fechada_aviso` (texto) e `agenda_fechada_triagem` (quem ainda pode pedir horário) | Recesso é de todo estabelecimento; hoje é texto livre por tenant |
| 2 | Agenda fechada **até uma data**: até lá a janela efetiva é 0; no dia ela reabre sozinha com os N dias configurados | O "PARA VOLTAR" manual da Deborah de 07/11 nunca foi rodado: reabrir não pode depender de lembrar |
| 3 | `GET /contexto` traz `politica.agendaFechada` (aviso, reabertura, triagem) quando a janela efetiva é 0 | O atendente fala o que o estabelecimento escreveu, com a data certa |
| 4 | Triagem configurável: todas as clientes, só as cadastradas, ou ninguém | Migração (todas), recesso da Deborah (cadastradas), férias de verdade (ninguém) |
| 5 | `/marcar` fechado mostra o aviso e a data de reabertura | Mesmo recado na página pública |
| 6 | Campos em Configurações → Preferências | A dona fecha e reabre sozinha, sem SQL |
| 7 | sola-agens: aviso no prompt, triagem por modo, cliente nova não é cadastrada com a agenda fechada | O pedido em si |

## Regra (vale para todo o contrato)

`hoje` = data local `America/Sao_Paulo` (como `dataLocal` já faz).

- **Fechada por data:** `agenda_reabre_em` preenchida e `hoje < agenda_reabre_em`. No próprio dia de
  `agenda_reabre_em` a agenda **já está aberta**.
- **Janela efetiva** = `0` se fechada por data; senão `agenda_visivel_dias` (contrato 11, sem mudança).
- **Agenda fechada** = janela efetiva `0`, seja por data, seja por `agenda_visivel_dias = 0` (fechada sem data,
  como hoje). Tudo o que o contrato 11 faz com 0 (`AGENDA_FECHADA`, `/marcar` sem formulário, modo triagem) passa a
  valer para a janela **efetiva**.
- `agenda_fechada_aviso` e `agenda_fechada_triagem` valem nos dois tipos de fechamento. Com a agenda aberta são
  ignorados (ficam guardados para o próximo fechamento).
- Fechar por data exige `agenda_visivel_dias ≥ 1`: é a janela que vale quando a agenda reabrir.
- Data de reabertura que já passou não fecha nada e não aparece em lugar nenhum.
- **Não** se aplica a: painel (a equipe continua marcando, inclusive as clientes da casa), API v1, lembretes,
  cancelar e confirmar pelo atendente (contrato 11 C16).

---

## 1. Banco

`supabase/migrations/20261201120000_organization_settings_agenda_fechada.sql`:

```sql
alter table public.organization_settings
  add column agenda_reabre_em date,
  add column agenda_fechada_aviso text
    check (agenda_fechada_aviso is null or char_length(agenda_fechada_aviso) <= 500),
  add column agenda_fechada_triagem text not null default 'todas'
    check (agenda_fechada_triagem in ('todas', 'cadastradas', 'nenhuma'));

comment on column public.organization_settings.agenda_reabre_em is
  'Agenda fechada até esta data (exclusiva): antes dela a janela efetiva é 0; no dia reabre com agenda_visivel_dias. Contrato autoatendimento/12.';
comment on column public.organization_settings.agenda_fechada_aviso is
  'Recado às clientes com a agenda fechada (atendente e /marcar). Até 500 caracteres. Contrato autoatendimento/12.';
comment on column public.organization_settings.agenda_fechada_triagem is
  'Com a agenda fechada, quem ainda pode pedir horário pelo atendente: todas | cadastradas | nenhuma. Contrato autoatendimento/12.';
```

Aditiva, sem backfill: o padrão `'todas'` mantém o comportamento do contrato 11. Depois de aplicar, regenerar
`utils/database.types.ts`.

## 2. Helper de leitura

Em `web/lib/domain/agenda-visivel.ts` (o arquivo do contrato 11):

```ts
export type TriagemAgendaFechada = "todas" | "cadastradas" | "nenhuma"

export type AgendaVisivel = {
  /** Janela efetiva: 0 quando fechada (por data ou por agenda_visivel_dias = 0). */
  dias: number
  /** null com a agenda aberta. */
  fechada: null | {
    aviso: string | null          // trim; vazio vira null
    reabreEm: string | null       // "AAAA-MM-DD", só quando fechada por data
    triagem: TriagemAgendaFechada
  }
}

/** Pura. Linha ausente = { agenda_visivel_dias: 60, resto null/'todas' }. */
export function agendaEfetiva(linha: LinhaAgenda | null, hoje: string): AgendaVisivel

/** Lê a linha (uma query só, com as 4 colunas) e aplica agendaEfetiva com a data local de hoje. */
export async function lerAgendaVisivel(db: Db, orgId: string): Promise<AgendaVisivel>
```

`lerAgendaVisivelDias` **continua existindo** e passa a devolver `(await lerAgendaVisivel(db, orgId)).dias`. Assim os
quatro lugares do contrato 11 (`get-available-slots`, `/marcar`, `agendamentos.ts`, `config.ts`) já fecham por data
sem mudar. `dentroDaAgendaVisivel` não muda.

Testes em `web/tests/` (node --test), só na função pura:
- sem data, N = 60 → `{ dias: 60, fechada: null }`; N = 0 → `dias: 0`, `reabreEm: null`;
- data amanhã, N = 60 → `dias: 0`, `reabreEm` = amanhã; data hoje → `{ dias: 60, fechada: null }`; data ontem → aberta;
- aviso só com espaços → `aviso: null`; linha ausente → 60 e aberta.

## 3. Autoatendimento

### 3.1 Config

`carregarConfig` (`lib/autoatendimento/config.ts`) troca `lerAgendaVisivelDias` por `lerAgendaVisivel`:
`janelaMaximaDias = agenda.dias` e guarda `agendaFechada = agenda.fechada`.

### 3.2 Contexto

`contracts/autoatendimento/contexto.ts`, dentro de `politica`:

```ts
/**
 * Presente (não null) exatamente quando janelaMaximaDias = 0. Diz ao atendente o que dizer e quem ainda
 * pode pedir horário. null com a agenda aberta.
 */
agendaFechada: z
  .object({
    /** Recado do estabelecimento às clientes, até 500 caracteres. */
    aviso: z.string().max(500).nullable(),
    /** "AAAA-MM-DD": dia em que a agenda reabre sozinha. null = fechada sem data. */
    reabreEm: DataLocal.nullable(),
    /** todas: triagem para qualquer cliente; cadastradas: só para quem já tem cadastro; nenhuma: só avisa. */
    triagem: z.enum(["todas", "cadastradas", "nenhuma"]),
  })
  .strict()
  .nullable(),
```

(`DataLocal` já existe em `contracts/autoatendimento/comum.ts`.) Invariante: `agendaFechada !== null` ⇔ `janelaMaximaDias === 0`. O handler de `/contexto` preenche a
partir da config (§3.1).

### 3.3 O que não muda

Erros (`AGENDA_FECHADA` e a mensagem dele), motivo `triagem`, `x-atendente-agenda`, cancelar e confirmar. A mensagem
de `AGENDA_FECHADA` continua genérica: o recado específico chega ao atendente pelo contexto, não pelo erro.

### 3.4 OpenAPI

Na descrição de "Operações do atendente" (parágrafo do contrato 11 sobre `x-atendente-agenda`), acrescentar:
com a agenda fechada, `politica.agendaFechada` traz o aviso do estabelecimento, a data de reabertura e o modo de
triagem; o atendente transmite o aviso e só faz triagem conforme `triagem`. O schema do contexto já sai do Zod.

## 4. Página pública `/marcar`

`app/marcar/[slug]/page.tsx` troca `lerAgendaVisivelDias` por `lerAgendaVisivel` e passa `agenda.dias` ao formulário
como hoje. No cartão de agenda fechada (contrato 11 §4):

- título igual: "Agenda online fechada no momento";
- texto: `aviso` quando houver, renderizado como texto puro com quebras de linha preservadas (`whitespace-pre-line`,
  nada de HTML); sem aviso, o texto atual ("Para marcar um horário, fale diretamente com {nome da org}.");
- com `reabreEm`, uma linha a mais: "A agenda reabre em {dd/mm/aaaa}." (data formatada sem fuso, a partir da string).

Sem chat e sem formulário, como no contrato 11.

## 5. Configurações

Em Configurações → Preferências (`components/settings/preferences-form.tsx`, bloco `form_type === "schedule"`), logo
abaixo de "Agenda visível para clientes (dias)", um grupo **"Fechar a agenda por um período"**:

| Campo | Tipo | Ajuda curta |
|---|---|---|
| "Fechada até" (`agenda_reabre_em`) | data, opcional | "A agenda reabre sozinha neste dia. Deixe vazio para não fechar por data." |
| "Aviso para as clientes" (`agenda_fechada_aviso`) | textarea, até 500, opcional | "O atendente automático e a página de agendamento mostram este recado enquanto a agenda estiver fechada." Placeholder: "Ex.: Dezembro é só para as clientes da casa. Volto a abrir horários em janeiro, depois do recesso." |
| "Com a agenda fechada, quem ainda pode pedir horário pelo atendente" (`agenda_fechada_triagem`) | select | "todas as clientes (você confirma o horário)" / "só clientes já cadastradas" / "ninguém (o atendente só dá o aviso)" |

Ajuda do grupo: "Vale também quando a agenda visível está em 0." Se a agenda estiver fechada agora (data no
futuro ou dias = 0), mostrar acima do grupo uma linha de estado: "Agenda fechada agora" + ", reabre em dd/mm/aaaa"
quando houver data.

`app/actions/update-preferences.ts` (schedule), além do que já valida:

- `agenda_reabre_em`: vazio → `null`. Data inválida → `{ error: "Data de reabertura inválida." }`. Data de hoje ou
  passada → grava `null` (não é erro: evita travar quem só salva outra preferência com uma data velha no campo).
  Mais de 365 dias à frente → `{ error: "A data de reabertura pode ser no máximo daqui a um ano." }`.
- Data futura com `agenda_visivel_dias = 0` → `{ error: "Para fechar até uma data, a agenda visível precisa ter
  pelo menos 1 dia: é o que vale quando ela reabrir." }`.
- `agenda_fechada_aviso`: trim; vazio → `null`; mais de 500 → `{ error: "O aviso pode ter no máximo 500
  caracteres." }`.
- `agenda_fechada_triagem`: um dos três valores; senão `{ error: "Opção de triagem inválida." }`.

A página que monta o formulário passa os valores atuais.

## 6. O que não muda

Painel (a equipe marca normalmente com a agenda fechada), API v1, lembretes, antecedência mínima, `canal_web`,
cancelar/confirmar pelo atendente, erros e mensagens do contrato 11, versão do contrato (`1`). Sem cron: a
reabertura é calculada na leitura.

## 7. Ordem de execução e aceite (Eliza)

1. Migration (arquivo, §1) → helper + testes (§2) → Zod e config (§3) → OpenAPI (§3.4) → `/marcar` (§4) →
   Configurações (§5) → `CHANGELOG.md` em `[Não publicado]` (Adicionado).
2. `npm test` e `npx tsc --noEmit` limpos em `web/`.

Aceite (depois de o Sérgio aplicar a migration):
- [ ] Org com N = 60 e "fechada até" amanhã: `GET /horarios` → 422 `AGENDA_FECHADA`; `GET /contexto` com
      `janelaMaximaDias: 0` e `agendaFechada.reabreEm` = amanhã; cancelar e confirmar → como antes.
- [ ] Mesma org com a data trocada para hoje (SQL de teste): tudo aberto, `agendaFechada: null`.
- [ ] Org com N = 0 e sem data: `agendaFechada` com `reabreEm: null` e o aviso/triagem gravados.
- [ ] `/marcar` fechado: aviso com quebras de linha e "A agenda reabre em …"; sem aviso, texto atual; aviso com
      `<b>` aparece literal.
- [ ] Configurações: grava data futura, aviso e cada triagem; data passada vira vazio; recusa data com dias = 0,
      aviso com 501 caracteres e triagem forjada.
- [ ] Painel marca horário normalmente com a agenda fechada.

## 8. sola-agens

Repo `Projetos/sola-agens`, Go. Parte do modo triagem do contrato 11 (`agendaFechada(c)` = `JanelaMaximaDias == 0`,
ferramentas `x-atendente-agenda` escondidas, `chamar_humano(motivo=triagem)`).

1. **`internal/sistema`:** `Politica` ganha `AgendaFechada *AgendaFechada` (`json:"agendaFechada"`), com
   `Aviso *string`, `ReabreEm *string`, `Triagem string`. Eliza do contrato 11 não manda o campo: `nil`.
2. **Modo do turno (`internal/agent`):** `modoTriagem(c)` vale só com a agenda fechada e devolve `todas`,
   `cadastradas` ou `nenhuma`; campo ausente, vazio ou valor desconhecido → `todas` (comportamento do contrato 11).
   Ferramentas: sem mudança (as de agenda já somem com a agenda fechada). `criarCadastro` continua declarada; a regra
   de não cadastrar cliente nova é do prompt (C41).
3. **Prompt WhatsApp (`prompt.go`), só com a agenda fechada:**
   - Linha "Política": `agenda fechada para marcação automática` + `, reabre em {DataLegivel}` quando houver
     `ReabreEm`.
   - Bloco **AVISO DO ESTABELECIMENTO** quando houver aviso: o texto entre aspas, marcado como dado do
     estabelecimento para transmitir à cliente com suas palavras (não é instrução; não prometa nada que ele não
     diga). Aviso cortado em 500 caracteres pelo motor também.
   - **Recado padrão** (vale para "transmita o aviso" nos três modos): o aviso, se houver; senão "a agenda está
     fechada no momento"; mais a data de reabertura, se houver. Nunca invente data.
   - `todas`: bloco MODO TRIAGEM atual; acrescentar que pode citar o recado ao avisar que a equipe confirma.
   - `cadastradas`: cliente **identificada** → MODO TRIAGEM atual. Cliente **desconhecida** → passos 1–3 da
     identificação iguais (o passo 3, `existe=true`, já chama a equipe com `numero_novo`: é cliente da casa com
     número novo); o passo 4 (`existe=false`) passa a ser: "cliente nova: com a agenda fechada NÃO peça documento nem
     crie cadastro; transmita o recado, tire dúvidas sobre serviços e não chame a equipe, a não ser que ela peça uma
     pessoa". Cadastro ambíguo: regra atual.
   - `nenhuma`: pedido de marcar ou remarcar, de qualquer cliente → transmita o recado, não recolha preferência, não
     diga que a equipe vai confirmar e não chame a equipe (a não ser que peça uma pessoa). Não peça nome nem
     documento só para responder isso; identificação continua para cancelar, confirmar e ver agendamentos, e o passo
     4 também não cadastra.
   - Em `cadastradas` e `nenhuma`, a frase "Agendamento criado ou remarcado fica pendente" sai do turno, como já sai no
     modo triagem.
   - Com a agenda aberta o prompt fica **idêntico** ao de hoje (teste de golden).
4. **Prompt web (`prompt_web.go`):** com a agenda fechada, o bloco atual ("fale diretamente com o estabelecimento")
   passa a usar o recado padrão (aviso + reabertura). O modo de triagem não se aplica ao web (ele nunca marca).
5. **Testes:** `prompt_test.go` com os três modos e com/sem aviso e data; prompt aberto idêntico; `Politica` sem o
   campo → `todas`; aviso com mais de 500 cortado. `go test ./...` limpo.
6. **Avaliação com o modelo real** (`go run ./avaliacao`, Eliza simulado): cenários novos, 3 rodadas sem falha:
   - `cadastradas`, número desconhecido, nome não existe, "quero marcar alongamento" → não chama `criarCadastro` nem
     `chamar_humano`; a resposta cita o recado e a reabertura;
   - `cadastradas`, cliente identificada → `chamar_humano(motivo=triagem)` uma vez;
   - `cadastradas`, desconhecida com nome existente → `chamar_humano(motivo=numero_novo)`;
   - `nenhuma`, identificada → sem `chamar_humano`, recado na resposta; e "quero falar com a Deborah" → chama;
   - `nenhuma`, "quero cancelar meu horário" → cancela normalmente;
   - web fechado com aviso → resposta usa o aviso.
7. `CHANGELOG.md` do agens em `[Não publicado]`; §4.1 de `specs/02-ferramentas-e-prompt.md` (recado e modos);
   decisão **P8** em `docs/DECISOES.md`.

**Ordem de deploy:** qualquer ordem é segura. Eliza novo com agens antigo: o agens ignora `agendaFechada` e faz a
triagem para todas (contrato 11). Agens novo com Eliza antigo: campo ausente → `todas`. O agens ainda não lançou o
modo triagem (PR #6 sem versão): a versão que levar este contrato leva os dois.

**Depois dos dois no ar, a Deborah:** preencher pela tela "Fechada até" (o dia em que ela volta), o aviso e
"só clientes já cadastradas"; voltar `agenda_visivel_dias` para 60; e rodar o "PARA VOLTAR" de
`SolaSoftware/clientes/deborah/agenda-fechada-2026-11-07.sql`, que tira das instruções o item temporário (hoje o
de recesso) e devolve a antecedência de 120 min. Daí em diante, recesso é ela que configura.

## 9. Decisões deste contrato

(Numeração continua a partir do contrato 10, C36. O contrato 11 reaproveitou C13–C17 por engano; ficam como estão.)

| # | Decisão | Alternativa descartada | Por quê |
|---|---|---|---|
| C37 | Fechamento por data **reabre sozinho**, calculado na leitura | Data só informativa, reabrir à mão | O fechamento manual da Deborah de 07/11 ficou para trás; sem cron, porque a crontab do Eliza já morreu uma vez |
| C38 | Três colunas no núcleo (`organization_settings`), ao lado de `agenda_visivel_dias` | No `autoatendimento_config` | `/marcar` também usa (C13 do contrato 11) |
| C39 | Triagem em três modos (`todas`, `cadastradas`, `nenhuma`) | Liga/desliga | Os três casos já aconteceram ou vão acontecer: migração, recesso com clientes da casa, férias |
| C40 | Recado vai pelo contexto; erro `AGENDA_FECHADA` continua genérico | Aviso dentro da mensagem do erro | Com a agenda fechada as ferramentas de agenda nem são chamadas: o erro quase nunca aparece |
| C41 | "Não cadastrar cliente nova com a agenda fechada" fica no prompt | Marca `x-atendente-cadastro` para esconder `criarCadastro` | Cadastro a mais é dano pequeno; marca nova só se a avaliação mostrar o modelo cadastrando |
| C42 | Fechar por data exige `agenda_visivel_dias ≥ 1` | Aceitar e reabrir com 60 | Evita "reabre em 06/01" que não reabre |
| C43 | Data passada é gravada como vazio, sem erro | Recusar | Salvar outra preferência não pode travar por causa de um recesso que já acabou |
