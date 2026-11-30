# Métricas DORA — Sprint 2

Gerado por `scripts/dora.sh` (dados da API do GitHub via `gh` e `jq`). Primeira medição em 2026-11-10. **Medição final em 2026-11-30**, depois do merge dos PRs #26 e #27.

## O que é uma implantação

**Deployment = merge na `main` com o CI do push verde.** O projeto não tem ambiente publicado: a API sobe com `docker compose` e o app roda no Expo Go. A `main` verde é o ponto em que qualquer pessoa clona e roda a versão nova, então é ali que a mudança é entregue. Cada PR mergeado na `main` conta como um deployment.

## Definições

| Métrica | Definição usada |
|---|---|
| Tempo de espera da mudança (lead time) | Do primeiro commit do PR até o merge. A espera do PR (abertura → merge) é medida à parte, porque é o gargalo do fluxo (ver `docs/fluxo-de-valor.md`). |
| Frequência de implantação | Merges na `main` por semana ISO. |
| Taxa de falha de mudança | (a) Execuções `failure` do CI nos pushes para a `main` ÷ execuções concluídas. (b) Deployments que levaram um defeito ao usuário e precisaram de correção ÷ deployments. |
| Tempo de recuperação | Do defeito percebido até o deployment da correção. |

**Período.** De 2026-11-06 (início do trabalho na Sprint 2) a 2026-11-30. Para a Sprint 1: `SINCE=2026-10-01 bash scripts/dora.sh`.

## Como reproduzir

```bash
gh auth login        # uma vez
bash scripts/dora.sh
```

A saída não depende do horário de execução: duas execuções seguidas produzem o mesmo texto (conferido com `diff`). O script usa `--limit 40` em `gh pr list`, porque pedir `commits` com um limite maior estoura o limite da API GraphQL.

## Resultado (2026-11-30)

### Lead time e espera, por PR

| PR | Semana do merge | Primeiro commit → merge | Abertura → merge |
|---|---|---|---|
| #11 | 2026-W46 | 69,3 h | 68,9 h |
| #21 | 2026-W46 | 93,6 h | 0,1 h |
| #23 | 2026-W46 | 0,1 h | 0,1 h |
| #24 | 2026-W46 | 0,1 h | 0,1 h |
| #25 | 2026-W46 | 0,1 h | 0,1 h |
| #26 | 2026-W49 | 478,2 h | 478,2 h |
| #27 | 2026-W49 | 477,7 h | 477,7 h |

- Mediana do lead time: **69,3 h**. Média: 159,9 h.
- Mediana da espera do PR: **0,1 h**. Média: 146,5 h.

A distribuição é bimodal. Há PRs mergeados na mesma sessão em que foram abertos (#21, #23–#25: espera de 0,1 h). E há PRs que esperaram dias, porque ninguém voltou ao repositório (#11: 2,9 dias; #26 e #27: 19,9 dias). A mediana de 0,1 h esconde isso. Por esse motivo a tabela traz cada PR.

### Frequência de implantação, por semana

| Semana | Deployments |
|---|---|
| 2026-W45 (02–08/11) | 0 |
| 2026-W46 (09–15/11) | 5 |
| 2026-W47 (16–22/11) | 0 |
| 2026-W48 (23–29/11) | 0 |
| 2026-W49 (30/11) | 2 |

Total: **7 deployments em 25 dias**, concentrados em 2 dias (09–10/11 e 30/11).

### Taxa de falha de mudança

- **(a) CI na `main`: 0 de 7 execuções (0%).** Desde a proteção da `main` (10/11), código com CI vermelho não entra. A falha provocada no PR #22 ficou na branch do PR e não chegou à `main`.
- **(b) Defeito entregue: 1 de 7 deployments (14%).** O #21 levou à `main` o cliente da API que mandava `Content-Type: application/json` em POST sem corpo. "Criar dupla" e o check-in falhavam no celular. O CI não pegou o defeito, porque os testes do app usavam um `fetch` falso e a API nunca recebia o corpo vazio. O defeito apareceu no primeiro teste manual e foi corrigido pelo #27.

### Tempo de recuperação

- **1 incidente.** Percebido em 10/11 às 14:35 (teste manual no Expo Go, relato no log da sessão). Correção pronta, com CI verde, às 14:38. Merge e `main` verde em 30/11 às 12:20.
- **Tempo de recuperação: 477,8 h (19,9 dias).** A correção levou 3 min. O resto foi espera pelo merge.

## Sprint 1 ao lado da Sprint 2

| | Sprint 1 (out/2026) | Sprint 2 (06–30/11) |
|---|---|---|
| Deployments na `main` | 1 (#9) | 7 |
| Lead time do PR | 183,4 h | mediana 69,3 h |
| Espera do PR | 182,6 h | mediana 0,1 h; máxima 478,2 h |
| CI na `main` | sem proteção | protegida, 0% de falha |
| Testes automatizados | 4 arquivos de teste na API | API 64, app 33 |

## Interpretação

**O que os números dizem.**

- **O pipeline protege a `main`.** Nenhum deployment quebrou o build ou os testes (taxa (a) de 0%), e o PR #22 mostrou o bloqueio funcionando.
- **A entrega acontece em rajadas.** As sessões de trabalho produzem vários deployments seguidos, e entre elas o repositório fica parado por semanas. A frequência média (cerca de 2 por semana) descreve mal o processo: houve 3 semanas com zero.
- **A espera domina.** Quando o PR é mergeado na mesma sessão, a espera é de minutos. Quando a sessão acaba antes do merge, a espera vai até a próxima sessão. O tempo de recuperação de 19,9 dias tem a mesma causa: a correção ficou pronta em 3 min.
- **O CI verde não garante que o produto funciona.** A taxa (b) de 14% mostra um defeito que os testes não pegavam. O teste manual no celular é uma etapa do fluxo que o pipeline não cobre.

**O que os números não dizem.**

- **Amostra pequena.** São 7 deployments. As medianas descrevem este semestre e não servem de previsão.
- **Não medem esforço.** O lead time de 478 h do #26 não quer dizer 478 h de trabalho: o processamento real foi de minutos (ver `docs/fluxo-de-valor.md`).
- **Não medem qualidade do produto.** O CI não roda o app num celular, e a taxa (a) não teria visto o defeito do #21.
- **Merges em cadeia (#12–#20).** Esses 9 PRs foram mergeados cada um na branch do anterior, não na `main`. O script os exclui (`--base main`). O conteúdo chegou à `main` pelo PR #21. Por isso o lead time dele (93,6 h) vai do primeiro commit da pilha até o merge, e a espera dele é de 0,1 h. Medida em todos os PRs #11–#20, a mediana da espera foi de **92,8 h**: esse é o valor "antes" da melhoria T7.
- **Trabalho solo.** Não há revisão por outra pessoa. A espera do PR é a espera do próprio autor até voltar ao repositório.
- **Tempo de recuperação com fonte local.** O horário em que o defeito foi percebido vem do log da sessão do Claude Code, não do GitHub.
