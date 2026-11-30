# Fluxo de valor

Mapa do fluxo real do EloHabits, da ideia ao "no ar", com tempos medidos em três itens concluídos, o gargalo e a melhoria testada (T6 e T7 da Sprint 2). Medição feita em 2026-11-30.

**Horas corridas**, não úteis: o relógio conta noites, fins de semana e dias sem trabalho. Num projeto solo feito nas brechas do trabalho e de outras disciplinas, as horas corridas são as que o usuário do produto sentiria. Horários em UTC.

## O fluxo real

"No ar" = deployment: merge na `main` com o CI do push verde (definição em `docs/metricas-02.md`). O projeto não tem ambiente publicado.

```mermaid
flowchart LR
    I[Ideia] --> B[Backlog<br/>issue]
    B --> R[Ready<br/>dono e Target date]
    R --> P[In progress<br/>branch e commits]
    P --> PR[PR aberto]
    PR --> CI[CI do PR<br/>~2 min]
    CI --> E{{Espera pelo merge<br/>fora do quadro}}
    E --> M[Merge na main]
    M --> CM[CI na main<br/>~2 min]
    CM --> D([No ar:<br/>main verde])
    D -.-> T{{Teste manual no celular<br/>fora do quadro}}
    T -.->|bug| B
```

Etapas que o quadro não mostra:

- **Espera pelo merge.** O cartão fica em In review, mas nada acontece: o CI já terminou e o PR espera alguém revisar e mergear. Num projeto solo, esse alguém é o próprio autor.
- **CI na `main`.** Roda depois do merge. É ele que fecha o deployment.
- **Teste manual no celular (Expo Go).** Acontece depois do deployment, fora do quadro. Foi nele que apareceu o bug do item C, que voltou ao início do fluxo como correção.

## Três itens concluídos

Fontes:

- **API do GitHub**: datas dos commits, abertura e merge dos PRs (`gh pr list --json createdAt,mergedAt,commits`).
- **Execuções do CI**: `gh run list --json createdAt,updatedAt`.
- **Logs das sessões do Claude Code** (`~/.claude/projects/-home-joao-Documents-EloHabits/*.jsonl`): horário de início e fim das sessões de trabalho. Todo o trabalho de código foi feito nessas sessões.

Os tempos de processamento marcados **(est.)** são estimados pela janela da sessão ou dos commits. São limites superiores: a janela conta o tempo em que a sessão estava aberta, não só o tempo de trabalho efetivo.

### Item A — PR #11: política das colunas, prática XP, spec e plano

| Etapa | Início | Fim | Processamento | Espera | Fonte |
|---|---|---|---|---|---|
| Escrita (commits) | 06/11 15:57 | 06/11 16:59 | 1,03 h (est.) | — | 1º e último commit do PR |
| CI do PR | 06/11 16:59 | 06/11 17:00 | 0,02 h | — | `gh run list` |
| Espera pelo merge | 06/11 17:00 | 09/11 13:15 | — | 68,24 h | CI verde → `mergedAt` |
| CI na `main` | 09/11 13:15 | 09/11 13:16 | 0,03 h | — | `gh run list` (push) |
| **Total** | | | **1,08 h** | **68,24 h** | |

Lead time (1º commit → `main` verde): **69,3 h**. Eficiência de fluxo: 1,08 ÷ 69,3 = **1,6%**.

### Item B — lote do MVP: PRs #12–#20, levados à `main` pelo #21

Cadastro e login, duplas, domínio (fuso, streak, mascote), hábitos e check-ins, status, app Expo e compose. Os nove PRs foram abertos juntos e mergeados em cadeia (cada um na branch do anterior), por isso são medidos como um lote.

| Etapa | Início | Fim | Processamento | Espera | Fonte |
|---|---|---|---|---|---|
| Implementação (sessão) | 06/11 14:11 | 06/11 16:36 | 2,41 h (est.) | — | log da sessão; último CI verde do PR #20 |
| Espera pelo merge | 06/11 16:36 | 10/11 13:04 | — | 92,47 h | CI verde → início da sessão de merge |
| Merges em cadeia e correção pelo PR #21 | 10/11 13:04 | 10/11 13:38 | 0,57 h (est.) | — | log da sessão; CI verde na `main` |
| **Total** | | | **2,97 h** | **92,47 h** | |

Lead time (início da sessão → `main` verde): **95,4 h**. Eficiência de fluxo: 2,97 ÷ 95,4 = **3,1%**.

Os 0,57 h finais são retrabalho: os merges em cadeia não levaram o código à `main`, e foi preciso abrir o #21 para levá-lo. A sessão de 06/11 também produziu o item A, então os dois processamentos se sobrepõem.

### Item C — PR #27: POST sem corpo não envia `Content-Type` JSON

O bug apareceu no primeiro teste no Expo Go: "Criar dupla" e o check-in davam "Erro inesperado".

| Etapa | Início | Fim | Processamento | Espera | Fonte |
|---|---|---|---|---|---|
| Diagnóstico, teste vermelho e correção | 10/11 14:35 | 10/11 14:36 | 0,02 h | — | mensagem do teste manual no log da sessão → abertura do PR |
| CI do PR | 10/11 14:36 | 10/11 14:38 | 0,03 h | — | `gh run list` |
| Espera pelo merge | 10/11 14:38 | 30/11 12:18 | — | 477,66 h | CI verde → `mergedAt` |
| CI na `main` | 30/11 12:18 | 30/11 12:20 | 0,04 h | — | `gh run list` (push) |
| **Total** | | | **0,09 h** | **477,66 h** | |

Lead time (bug relatado → `main` verde): **477,8 h** (19,9 dias). Eficiência de fluxo: 0,09 ÷ 477,8 = **0,02%**.

### Resumo

| Item | Processamento | Espera | Lead time | Eficiência | Espera ÷ lead time |
|---|---|---|---|---|---|
| A (#11) | 1,08 h | 68,24 h | 69,3 h | 1,6% | 98,4% |
| B (#12–#21) | 2,97 h | 92,47 h | 95,4 h | 3,1% | 96,9% |
| C (#27) | 0,09 h | 477,66 h | 477,8 h | 0,02% | 99,98% |
| **Média** | | | **214,2 h** | **1,6%** | |

## Gargalo: a espera pelo merge

Nos três itens, mais de 96% do lead time é a espera entre o CI verde do PR e o merge. O CI leva cerca de 2 min (entre 0,6 e 2,6 min em todas as execuções do semestre). O trabalho de escrever o código, com ajuda de IA, leva de minutos a poucas horas.

O número que mostra o gargalo é a **espera do PR (abertura → merge)**:

| PR | Espera | Período |
|---|---|---|
| #9 | 182,6 h | Sprint 1 |
| #11–#20 (mediana) | 92,8 h | 06–10/11 |
| #26 | 478,2 h | 10–30/11 |
| #27 | 477,7 h | 10–30/11 |

Num projeto solo, a fila do merge é a disponibilidade do único integrante. Quando ele não abre o GitHub, nada anda, mesmo com o PR pronto e o CI verde.

## Melhoria T7: bloco diário fixo de revisão

- **Problema.** Os PRs ficam abertos muito além do tempo de CI. Nos PRs #11–#20 a espera mediana (abertura → merge) foi de **92,8 h**, com CI de cerca de 2 min.
- **Hipótese.** Um bloco diário fixo de 30 min para revisar e mergear os PRs abertos reduz a espera, porque o PR deixa de depender de achar tempo avulso.
- **Mudança.** Todo dia útil, no mesmo horário, revisar o checklist de auto-revisão dos PRs abertos e mergear os que têm CI verde.
- **Dono.** João Freitas.
- **Métrica-alvo.** Mediana da espera do PR (abertura → merge), medida por `scripts/dora.sh`. É a mesma métrica que mostrou o gargalo.
- **Valor antes.** 92,8 h (PRs #11–#20, 06/11 a 10/11).
- **Valor-alvo.** ≤ 24 h.
- **Período.** De 2026-11-11 a 2026-11-18 (mínimo de 7 dias).

### Resultado: não melhorou

- **Valor depois: 477,9 h.** É a mediana da espera dos PRs mergeados depois do início da melhoria: #26 (478,2 h) e #27 (477,7 h). O valor ficou **cerca de 5 vezes pior** que o de antes e 19,9 vezes acima do alvo.
- **O bloco diário não foi executado.** Nenhum horário foi anotado em `docs/log-fluxo.md`, e não houve atividade no repositório entre 10/11 e 30/11. Os dois PRs ficaram prontos, com CI verde, por 20 dias.
- **Causa declarada pelo dono.** O trabalho e as outras disciplinas da faculdade ocuparam o tempo. Ficou difícil conciliar entrega contínua no repositório com essa carga.
- **O que o resultado ensina.** A hipótese supunha que a espera vinha da falta de um horário fixo. O dado mostra outra coisa: a espera vem da falta de tempo disponível. Um horário fixo não cria tempo. Ele só organiza o tempo que já existe. Num projeto de uma pessoa só, a melhoria precisa reduzir a dependência da disponibilidade dela. Por exemplo: merge automático quando o CI fica verde (o CI e a proteção da `main` já são a revisão mínima), ou PRs menores mergeados na mesma sessão em que são abertos. Os PRs #23–#25 fizeram isso e esperaram 0,1 h cada.
- **Amostra.** Só dois PRs no período "depois", abertos em 10/11, um dia antes do início da melhoria. Eles servem como medida porque esperaram o período inteiro dela.

## Como reproduzir

```bash
# espera e lead time por PR
gh pr list --repo jomasii/EloHabits --state merged --base main --limit 40 \
  --json number,createdAt,mergedAt,commits
# duração do CI
gh run list --repo jomasii/EloHabits --limit 80 --json event,headBranch,createdAt,updatedAt,conclusion
# resumo DORA
bash scripts/dora.sh
```

As janelas de sessão (itens B e C) vêm dos logs locais do Claude Code e não são reproduzíveis por terceiros. Por isso estão marcadas como estimadas.
