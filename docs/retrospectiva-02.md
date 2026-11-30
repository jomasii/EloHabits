# Retrospectiva 02 — Sprint 2 e semestre

Escrita em 2026-11-30, dia da entrega final. Projeto solo: os critérios que supõem time (revisão por outro integrante, fala de todos) não se aplicam, como declarado na retrospectiva 01.

Fontes: `docs/metricas-02.md` (DORA), `docs/fluxo-de-valor.md` (mapa, gargalo e melhoria T7), `docs/log-fluxo.md`, `docs/uso-de-ia.md`, `docs/evidencias/` e o quadro (GitHub Projects #2).

## As ações da retrospectiva 01, conferidas

| # | Ação | Feita? | Evidência |
|---|---|---|---|
| 1 | Bloco diário fixo de revisão de PRs (T7), com mediana da espera do PR ≤ 24 h | **Não** | Nenhum horário anotado em `docs/log-fluxo.md`; nenhuma atividade no repositório entre 10/11 e 30/11. A espera mediana dos PRs mergeados depois de 11/11 foi de 477,9 h (#26 e #27), contra 92,8 h antes e alvo de 24 h. Por quê: o trabalho e as outras disciplinas ocuparam o tempo (ver Causas). |
| 2 | Proibir PR empilhado: branch parte da `main`; apagar a branch ao mergear | **Sim** | `gh api repos/jomasii/EloHabits --jq .delete_branch_on_merge` → `true`. Todos os PRs de #22 a #38 têm base `main`. Pendência: as branches antigas da pilha (`feat/*`, `sprint1-*`, `docs/quadro-e-processo`) seguem no remoto. |
| 3 | Preencher `Start date` ao puxar o cartão e registrar cada PR em `docs/log-fluxo.md` | **Parcial** | Os PRs #21–#25 ficaram sem `Start date`. As datas de #26 e #27 e as linhas #24–#27 do log foram preenchidas só em 30/11, a partir das datas do GitHub. Os cartões T1–T10 também foram criados só em 30/11. A regra existia, mas dependia da mesma disponibilidade que faltou. |

As causas da retrospectiva 01 eram hipóteses nas etapas 3 a 5. O autor confirmou a etapa 2 (trabalho em blocos, sem tempo livre) e corrigiu a raiz: a falta não era de um horário reservado, era de tempo disponível. A ação 1 foi desenhada para a causa errada.

## Fatos da Sprint 2

1. **Pipeline entregue em 10/11.** O CI tem 4 jobs (`verificar`, `docker`, `compose-smoke`, `app`), a proteção da `main` exige os 4 e vale para administradores, e o PR #22 ficou bloqueado de propósito. O `docker compose up --build` sobe do zero e é testado no CI.
2. **20 dias sem atividade.** Entre 10/11 e 30/11 não houve commit, merge nem movimento no quadro. Os PRs #26 (README) e #27 (correção) esperaram 19,9 dias com CI verde.
3. **Entrega em rajadas.** 7 deployments em 25 dias, concentrados em 09–10/11 e em 30/11. Três semanas tiveram zero.
4. **Eficiência de fluxo de 1,6%.** Nos três itens medidos, mais de 96% do lead time foi espera pelo merge. O processamento foi de 0,09 h a 2,97 h.
5. **Um defeito passou pelo CI.** O cliente do app mandava `Content-Type: application/json` em POST sem corpo, e "Criar dupla" falhava no celular. Os testes do app usavam `fetch` falso e não viam o erro. O primeiro teste no celular, em 10/11, pegou o defeito. A correção levou 3 min e chegou à `main` 477,8 h depois.
6. **MVP de ponta a ponta em 30/11.** Cadastro, dupla, hábito, check-in dos dois e mascote Feliz com streak 1 (`docs/evidencias/teste-ponta-a-ponta.md`).
7. **Escopo cortado.** O dashboard de consistência (#8) foi cortado por prazo. O cartão estava em Done por engano e foi reaberto em 30/11.
8. **Sem daily meeting.** O autor não participou das dailies de 18, 23 e 25/11. Como o projeto é solo, não houve reunião de time para relatar andamento.
9. **README não testado por terceiro.** A T8 pede que alguém de fora siga o README e cronometre. Isso não foi feito. O README foi seguido só pelo autor e pelo CI: o job `compose-smoke` sobe o projeto do zero a cada PR.

## Evolução do processo, com dados

| Medida | Sprint 1 (out/2026) | Sprint 2 (06–30/11) | Fonte |
|---|---|---|---|
| Deployments na `main` | 1 | 7 | `scripts/dora.sh` |
| Espera do PR (abertura → merge) | 182,6 h (#9) | mediana 0,1 h; 92,8 h na pilha; 477,9 h depois de 11/11 | `docs/metricas-02.md` |
| Lead time do PR | 183,4 h | mediana 69,3 h | `docs/metricas-02.md` |
| `main` protegida | não | sim, 4 checks, 0% de falha no CI da `main` | `docs/evidencias/protecao-main.md` |
| Defeito entregue | sem medida | 1 de 7 deployments | `docs/metricas-02.md` |
| Testes automatizados | 4 arquivos na API | API 64, app 33 | CI |
| `docker compose` do zero | parcial | sim, testado no CI | job `compose-smoke` |
| Eficiência de fluxo | sem medida | 1,6% (média de 3 itens) | `docs/fluxo-de-valor.md` |
| PRs em cadeia | — | 9 (#12–#20), depois zero | `docs/log-fluxo.md` |

O que melhorou foi o que ficou automatizado: proteção da `main`, CI, compose e exclusão de branch ao mergear. Essas práticas funcionaram mesmo nos 20 dias sem atividade. O que dependia de disciplina manual não melhorou: bloco de revisão, datas no quadro e log de fluxo. A espera do PR, o gargalo da Sprint 1, piorou.

## Uso de IA

Base: `docs/uso-de-ia.md`.

- **Onde ajudou.** A IA barateou o processamento. A correção do #27 levou 1 min do relato ao PR, com teste vermelho antes. A API saiu com 64 testes. As métricas e o mapa saíram de dados do GitHub e dos logs de sessão, com comandos reproduzíveis.
- **Onde atrapalhou.** Nas instruções de processo que pareciam completas e não eram (a ordem de merge da pilha omitiu apagar as branches). No plano em sequência, que levou às branches empilhadas. Em verificações que não verificavam (o `diff` de duas saídas com erro). Em hipóteses de causa escritas com confiança antes de o autor confirmar (5 Porquês da retro 01).
- **O efeito no fluxo.** Com a IA, o processamento caiu para minutos ou poucas horas. A espera não mudou, porque depende de o autor abrir o GitHub. Por isso a eficiência de fluxo ficou tão baixa (1,6%): a IA acelerou a parte que já era rápida, e o gargalo ficou ainda mais à vista.
- **O que faria diferente.** Pedir à IA o que ela faz bem (código com teste, medição, texto). Não depender dela para lembrar etapas de processo: essas viram automação (auto-merge, exclusão de branch) ou checklist. E não aceitar causa proposta por ela sem confirmação.

## Causas (5 Porquês)

**Os PRs esperaram 20 dias com CI verde.**
1. Por que esperaram? Ninguém abriu o GitHub para mergear.
2. Por que ninguém abriu? O único integrante teve o tempo ocupado pelo trabalho e por outras disciplinas.
3. Por que o bloco diário não resolveu? Ele reservava um horário dentro de um tempo que não existia.
4. Por que o merge dependia de alguém? A proteção da `main` exige CI verde, mas o merge continuou manual. Num projeto solo, o merge manual não acrescenta revisão de outra pessoa, só espera.
5. Causa raiz: o processo tratou a disponibilidade do autor como garantida. A etapa que mais dependia dela (o merge) era a única sem automação.

**Um defeito passou pelo CI.**
1. Por que passou? Os testes do app não falam com a API real.
2. Por que não falam? O cliente foi testado com `fetch` falso, e a API com testes de rota. Nenhum teste cobre os dois juntos.
3. Por que o teste no celular veio tarde? Foi deixado para o fim, depois de todas as telas prontas.
4. Causa raiz: o "pronto" do cartão exigia CI verde, e não o fluxo rodando no dispositivo.

## Ações para um próximo projeto (máximo 3)

| # | Ação | Como verificar |
|---|---|---|
| 1 | Ativar o auto-merge do GitHub: o PR entra sozinho quando os checks obrigatórios ficam verdes. Num projeto solo, a revisão fica no checklist antes de abrir o PR | Mediana da espera do PR ≤ 1 h em `scripts/dora.sh` |
| 2 | Pôr no "pronto" de cada história de tela o fluxo rodando no dispositivo, e ter um teste do cliente contra a API real no CI (compose + app) | Taxa de defeito entregue = 0 em `docs/metricas-02.md` |
| 3 | Planejar pela capacidade real: no início, declarar as horas por semana disponíveis e fatiar o escopo para caber nelas, com ao menos uma entrega na `main` por semana | Nenhuma semana com zero deployments na distribuição do `scripts/dora.sh` |

## Limitações

- A amostra é pequena: um autor, 7 deployments, 3 itens no mapa.
- As métricas foram fechadas depois do merge do #26, às 12:22 de 30/11. Os PRs de documentação mergeados depois (#38 e o desta retrospectiva) não entram na contagem.
- Parte dos tempos de processamento vem dos logs locais do Claude Code e é estimada (`docs/fluxo-de-valor.md`).
- O tempo de "menos de 10 minutos" do README não foi medido com uma pessoa de fora.
- O quadro e o log de fluxo foram completados em 30/11 a partir das datas do GitHub, não no momento de cada evento.
