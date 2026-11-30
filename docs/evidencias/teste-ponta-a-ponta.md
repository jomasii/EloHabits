# Teste de ponta a ponta do MVP

Feito em 2026-11-30, com a `main` no commit `e66a684` (depois do merge dos PRs #26 e #27).

## Ambiente

- API e banco com `docker compose up --build -d`. Os dois contêineres ficaram `healthy`, e `GET /health` respondeu `{"status":"ok"}`.
- App no Expo Go (Android), iniciado com `cd app && EXPO_PUBLIC_API_URL=http://192.168.1.206:3000 npx expo start`.
- Conta A no celular. Conta B (parceiro) por `curl`, direto na API, para fazer o papel da segunda pessoa.

## Roteiro e resultado

| # | Passo | Quem | Resultado |
|---|---|---|---|
| 1 | Cadastro e login | A (celular) | ok |
| 2 | Criar dupla | A (celular) | ok: código `58T8O3`. Antes do PR #27, este passo dava "Erro inesperado" |
| 3 | Cadastro, login e aceitar o convite | B (`curl`) | ok: `POST /duplas/aceitar` → 200 `{"ok":true}` |
| 4 | Sair da tela da dupla | A (celular) | ok, depois de tocar em "Já aceitou? Atualizar". A tela não consulta o servidor sozinha: a atualização é manual pelo botão |
| 5 | Criar hábito e fazer check-in | A (celular) | ok |
| 6 | Criar hábito e fazer check-in | B (`curl`) | ok: `POST /habitos` → 201; `POST /checkins` sem corpo → 201 |
| 7 | Status da dupla | B (`curl`) | `{"streak":1,"mascote":"feliz", ... "concluidoHoje":true}` para os dois |
| 8 | Tela Início | A (celular) | mascote Feliz e streak 1, sem erros |

## Observações

- **Código de convite ambíguo.** No passo 3, o código chegou ao parceiro como `58TO3`: faltou um caractere, e a resposta foi 404 `código inexistente`. O alfabeto do código (`src/infra/repos/pairs.ts`) mistura `O` com `0` e `I` com `1`, o que facilita erro de digitação. Fica registrado como melhoria para depois do prazo.
- **"Aceitar convite" de 10/11.** O erro relatado em 10/11 não se repetiu com um código válido. O único registro daquele dia era um 400 "código é obrigatório", de campo vazio.
- **Limitação.** O parceiro foi simulado por `curl`, não por um segundo celular. A API é a mesma que o app chama, mas as telas do parceiro não foram exercitadas neste teste.
