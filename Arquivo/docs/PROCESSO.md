# Processo

## Planejar

Quando pedirem "Planeje o dashboard", escreva o plano em `docs/PLANO_DASHBOARD.md` e não escreva código.

- Divida em 4 a 6 fases, cada uma sobre a anterior.
- Cada fase tem critérios de sucesso verificáveis, como checkboxes: testes que passam, comandos e saídas, chamadas à API e telas conferidas no navegador.
- Pare e espere a revisão.

## Implementar

Quando pedirem "Implemente o plano do dashboard", construa as fases em ordem. Em cada fase:

1. Construa, com testes.
2. Confira cada critério e corrija o que falhar.
3. Marque os critérios no plano e atualize `docs/STATUS.md`.

## Regras

- Testes nunca chamam um modelo de verdade. Use um modelo falso (stub).
- Avise antes de rodar algo que gaste API.
- Nunca baixe um limite nem desligue uma regra para um teste passar. Se uma regra parecer errada, pare e pergunte.
- Tudo precisa funcionar no Windows e no macOS.
