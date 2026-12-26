# Status

O laboratório em notebooks está pronto. O dashboard está pronto (`docs/PLANO_DASHBOARD.md`): todos os critérios do plano conferidos, testes passando e rodada completa com `gpt-6-luna`.

## O que existe

- `lab_reembolso_free.ipynb` e `lab_reembolso.ipynb`: dados, chamada única ao LLM com Structured Outputs e agente com `create_agent`, `get_funcionario` e `registrar_decisao`.
- `lab_reembolso_openai_luna.ipynb`: a mesma jornada só com `gpt-6-luna`.
- `backend/`: FastAPI e SQLite (`reembolso.db`), com leitura, decisões, passos, fila, resultado contra o gabarito e eventos SSE em `/api/eventos`.
- `agente/`: agente com `create_agent`, montado como no notebook. O executor lê o pedido e a política pela API, o pedido vai na mensagem e a política no prompt de sistema, e o modelo tem as ferramentas `consultar_funcionario` e `registrar_decisao`. `MODEL_NAME` escolhe `gpt-6-luna`, `openrouter/free` ou `falso`.
- `dashboard/`: React, Vite e TypeScript strict. Tela da fila (contadores, tabela, resultado, Processar fila, Recomeçar fila) e tela do pedido (relato, viagem, itens, comprovantes, funcionário, decisão, passos ao vivo, Processar pedido).

## Último resultado

| Modelo | Técnica | Pedidos | Acerto | Velocidade |
|---|---|---|---|---|
| gpt-6-luna | LLM (notebook) | 25 | 23 / 25 | 2,6 s por pedido |
| gpt-6-luna | Agente (notebook) | 25 | 23 / 25 | 6,6 s por pedido |
| gpt-6-luna | Agente (dashboard, configuração final) | 25 | 22 / 25 | 6,8 s por pedido |

Dashboard, por dificuldade: rotina 13 / 14, difícil 6 / 6, manual 3 / 5. Erros:

- P-1021 e P-1023 (manual): os mesmos erros do notebook. Dependem do manual interno, que fica fora do prompt.
- P-1002 (rotina): erro de conta. Reembolsou R$ 695,00 em vez de R$ 735,00.

### Rodadas até a configuração final (gpt-6-luna)

| Configuração | Pedidos | Acerto | Velocidade |
|---|---|---|---|
| Pedido e política só por ferramenta | 5 `tiny` | 4 / 5 | 9,5 s |
| Política no prompt, pedido por ferramenta | 25 | 20 / 25 | 10,1 s |
| Política no prompt, pedido na mensagem, quatro ferramentas | 25 | 21 / 25 | 9,0 s |
| Política no prompt, pedido na mensagem, duas ferramentas (final) | 25 | 22 / 25 | 6,8 s |

Os erros de rotina mudaram de pedido entre as rodadas (P-1003 e P-1009, depois P-1002 e P-1004, depois só P-1002). Isso indica variação do modelo com `reasoning_effort="low"`. Ferramentas a mais deixavam o agente mais lento, porque ele as chamava mesmo com o conteúdo já no prompt.

## Como rodar

Ver `README.md` para os notebooks, o dashboard e os testes.

## Pendências

Nenhuma. As telas foram conferidas pelo usuário no navegador em 16/11/2026.
