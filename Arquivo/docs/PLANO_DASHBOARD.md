# Plano do dashboard de reembolsos

Plano para construir o dashboard descrito em `docs/DASHBOARD.md`, com a stack de `docs/STACK.md` e os padrões de `docs/PADROES.md`. Cada fase usa o que a anterior entregou. Nenhuma fase altera `data/` ou os notebooks.

## Visão geral

```
dashboard/ (React)  --HTTP + SSE-->  backend/ (FastAPI + SQLite)  <--HTTP--  agente/ (create_agent)
                                          |
                                   reembolso.db  <- carga inicial de data/
```

- O backend é o único dono dos dados. O agente e o dashboard falam com ele por HTTP.
- O agente roda numa thread em segundo plano disparada pelo backend e chama a API pelo endereço do próprio backend (`API_URL`, padrão `http://127.0.0.1:8000`).
- A atualização ao vivo usa Server-Sent Events (`GET /api/eventos`). O backend publica um evento a cada mudança de status, passo ou decisão.
- O gabarito (`data/evals/avaliacoes.json`) só é lido pela rota de resultado. Nenhuma rota usada pelo agente devolve dados do gabarito.

### Rotas previstas

| Método e rota | operation_id | Usada por |
|---|---|---|
| GET `/api/pedidos` | `listar_pedidos` | dashboard |
| GET `/api/pedidos/{pedido_id}` | `consultar_pedido` | dashboard, agente |
| GET `/api/funcionarios/{funcionario_id}` | `consultar_funcionario` | dashboard, agente |
| GET `/api/politica` | `consultar_politica` | agente |
| GET `/api/fila` | `resumo_fila` | dashboard |
| POST `/api/pedidos/{pedido_id}/decisao` | `registrar_decisao` | agente |
| POST `/api/pedidos/{pedido_id}/passos` | `registrar_passo` | agente |
| GET `/api/pedidos/{pedido_id}/passos` | `listar_passos` | dashboard |
| POST `/api/pedidos/{pedido_id}/processar` | `processar_pedido` | dashboard |
| POST `/api/fila/processar` | `processar_fila` | dashboard |
| POST `/api/fila/recomecar` | `recomecar_fila` | dashboard |
| GET `/api/resultado` | `consultar_resultado` | dashboard |
| GET `/api/eventos` | `eventos` | dashboard |

### Tabelas do SQLite

- `funcionarios`: id, nome, cargo, área, status e o JSON completo do cadastro.
- `pedidos`: id, funcionário, JSON completo do pedido, status (`aguardando`, `processando`, `decidido`), início e fim do processamento.
- `decisoes`: pedido, decisão, valor, justificativa, modelo, registrada em.
- `passos`: pedido, ordem, tipo (`chamada`, `resposta_ferramenta`, `resposta_final`, `erro`), ferramenta, conteúdo, horário.

---

## Fase 1: Backend com dados e leitura

Criar `backend/` com FastAPI e SQLite. Na subida, se `reembolso.db` não existir, criar as tabelas e carregar `data/pedidos.json` e `data/funcionarios.json`. Rotas de leitura: pedidos, pedido, funcionário, política e resumo da fila.

Entregáveis: `backend/main.py`, `backend/db.py`, `backend/tests/`, novas bibliotecas no `requirements.txt` (`fastapi`, `uvicorn`, `httpx`, `pytest`).

Critérios de sucesso:

- [x] `pip install -r requirements.txt` instala tudo no `.venv` (conferido no macOS; no Windows o código só usa `pathlib` e não tem comando específico de sistema, mas não foi rodado aqui).
- [x] `python -m pytest backend` passa.
- [x] `uvicorn backend.main:app --reload` sobe e cria `reembolso.db` na raiz do projeto.
- [x] `GET /api/pedidos` devolve 25 pedidos, todos `aguardando`, com funcionário, cargo, cidade e valor solicitado.
- [x] `GET /api/pedidos/P-1001` devolve relato, viagem, itens e comprovantes iguais aos de `data/pedidos.json`.
- [x] `GET /api/funcionarios/F-101` devolve o cadastro de Ana Lima.
- [x] `GET /api/politica` devolve o texto de `data/politica_despesas.md` e não contém trecho de `data/manual_financeiro.md` (teste).
- [x] `GET /api/fila` devolve `{"aguardando": 25, "processando": 0, "decidido": 0, "em_andamento": false}`.
- [x] Pedido ou funcionário inexistente devolve 404.
- [x] `/docs` mostra todas as rotas com `operation_id` e docstring de uma linha.
- [x] Nenhuma rota desta fase lê `data/evals/` (teste que confere que só `consultar_resultado` cita a pasta, e teste que o pedido não traz campos do gabarito).

## Fase 2: Escrita, fila, resultado e eventos

Rotas que mudam o estado: registrar decisão, registrar passo, recomeçar a fila. Rota de resultado contra o gabarito. Canal de eventos SSE.

Regras desta fase:

- Registrar decisão aceita só `aprovar`, `recusar` ou `encaminhar` e valor maior ou igual a zero. Marca o pedido como `decidido`.
- Pedido já `decidido` não aceita nova decisão (409) até a fila ser recomeçada.
- Recomeçar apaga decisões e passos e volta os 25 pedidos para `aguardando`. Com processamento em andamento, devolve 409.
- Resultado: acerto = decisão igual e valor a até R$ 1 do gabarito, geral e por dificuldade (rotina, difícil, manual), e tempo médio por pedido decidido.

Critérios de sucesso:

- [x] `python -m pytest backend` passa, com testes para cada regra acima.
- [x] `POST /api/pedidos/P-1001/decisao` com `aprovar` e `905.0` deixa o pedido `decidido` e a fila em 24 / 0 / 1.
- [x] Uma segunda decisão no mesmo pedido devolve 409.
- [x] Decisão inválida (`aprovado`, valor negativo) devolve 422.
- [x] `POST /api/fila/recomecar` volta a fila para 25 / 0 / 0 e apaga os passos.
- [x] `GET /api/resultado` com a decisão certa de P-1001 mostra 1 acerto em 1 decidido, em rotina.
- [x] Teste com valor a R$ 0,99 do gabarito conta como acerto; a R$ 1,01, como erro.
- [x] `GET /api/eventos` envia um evento ao registrar decisão, passo e ao recomeçar (teste com cliente SSE e conferência com `curl -N`).

## Fase 3: Agente

Criar `agente/` com `create_agent` do LangChain e `langchain-openai`. O cliente da API tem `consultar_pedido`, `consultar_funcionario`, `consultar_politica`, `registrar_decisao` e `registrar_passo`, todos por HTTP. Configuração final, igual à do notebook: o executor lê o pedido e a política pela API e coloca o pedido na mensagem e a política no prompt de sistema; o modelo tem só as ferramentas `consultar_funcionario` e `registrar_decisao`. O executor do agente percorre o `stream` do LangGraph e grava cada chamada de ferramenta, cada resposta e a resposta final com `registrar_passo`.

Ligar o agente ao backend: `processar_pedido` e `processar_fila` marcam os pedidos como `processando` e rodam o agente numa thread em segundo plano, um pedido por vez. Só um processamento por vez (409 se já houver um).

Prompt: as instruções do notebook (`INSTRUCOES` de `lab_reembolso_openai_luna.ipynb`) mais uma linha sobre as ferramentas. O manual interno fica de fora.

Modelos: `MODEL_NAME` no `.env` escolhe entre `gpt-6-luna` (OpenAI, `reasoning_effort="low"`) e `openrouter/free` (OpenRouter).

Pedido em que o agente termina sem registrar decisão, ou em que dá erro: grava um passo `erro` e volta para `aguardando`.

Critérios de sucesso:

- [x] `python -m pytest agente backend` passa sem chamar nenhum modelo de verdade. Os testes usam um modelo falso que devolve chamadas de ferramenta roteirizadas.
- [x] Teste: com o modelo falso, processar P-1001 grava os passos em ordem (consultar pedido, consultar funcionário, consultar política, registrar decisão, resposta final) e deixa o pedido `decidido`.
- [x] Teste: processar a fila com o modelo falso decide os 25 pedidos e o status passa por `processando` em cada um.
- [x] Teste: `processar_pedido` num pedido `decidido` devolve 409 e não chama o modelo.
- [x] Teste: modelo falso que não registra decisão deixa o pedido `aguardando` com passo `erro`.
- [x] Teste: o prompt do agente não contém trecho do manual interno nem do gabarito, e o cliente HTTP do agente não tem função para `/api/resultado`.
- [x] Teste: `MODEL_NAME=gpt-6-luna` e `MODEL_NAME=openrouter/free` montam o cliente certo (sem fazer chamada).

## Fase 4: Dashboard com fila e pedido

Criar `dashboard/` com React, Vite e TypeScript em modo strict. O Vite encaminha `/api` para o backend. Duas telas:

- Fila: contadores de aguardando, processando e decidido no topo; tabela com pedido, funcionário, cargo, cidade, valor solicitado, status e decisão; botões Processar fila e Recomeçar fila.
- Pedido: relato, viagem, itens, comprovantes, cadastro do funcionário, decisão do agente (decisão, valor, justificativa), passos do agente e botão Processar pedido.

Visual de `docs/PADROES.md`: Inter e JetBrains Mono, fundo cinza claro, cartões brancos arredondados sem borda, cores das decisões e dos status, valores no formato R$ 1.250,00, sem emojis e sem pontos de exclamação.

Critérios de sucesso:

- [x] `npm install` e `npm run build` dentro de `dashboard/` terminam sem erro, com `strict: true` e nenhum `any` (`npx tsc --noEmit` e busca por `any`).
- [x] `npm test` passa (Vitest): formatação de R$ 1.250,00, cores por decisão e por status, renderização da fila com dados falsos.
- [x] No navegador, a fila mostra os 25 pedidos e os contadores 25 / 0 / 0. Conferido pelo usuário no navegador (16/11/2026).
- [x] No navegador, a tela de P-1001 mostra os seis itens, os comprovantes NF-11021 a RC-11025 em JetBrains Mono e o cadastro de Ana Lima. Conferido pelo usuário no navegador (16/11/2026).
- [x] Os botões aparecem desabilitados quando a ação não é possível (pedido decidido, processamento em andamento). Conferido em teste e pelo usuário no navegador.
- [x] A tela funciona em largura de notebook e de celular sem rolagem horizontal da página. Conferido pelo usuário no navegador (16/11/2026).

## Fase 5: Ao vivo e resultado

Ligar o dashboard ao canal de eventos. A fila, os contadores, a decisão e os passos se atualizam sozinhos. Adicionar o painel de resultado: acerto geral, acerto por dificuldade e tempo médio por pedido.

Para conferir sem gastar API, o backend aceita `MODEL_NAME=falso`, que usa o mesmo modelo falso dos testes com uma pequena pausa entre passos.

Critérios de sucesso:

- [x] `npm test` passa, com teste do consumo de eventos (EventSource simulado).
- [x] Com `MODEL_NAME=falso`, clicar em Processar fila no navegador mostra os contadores mudando e os status passando por processando até decidido, sem recarregar a página. Conferido pelo usuário no navegador (16/11/2026).
- [x] Na tela de um pedido em processamento, os passos aparecem um a um enquanto o agente trabalha. Conferido pelo usuário no navegador (16/11/2026).
- [x] O painel de resultado mostra acerto geral, por rotina, difícil e manual, e o tempo médio, e bate com `GET /api/resultado`. Conferido pelo usuário no navegador (16/11/2026).
- [x] Recomeçar fila volta tudo para aguardando na tela e zera o resultado. Conferido pelo usuário no navegador (16/11/2026).
- [x] Se o backend cair e voltar, o dashboard reconecta e mostra o estado atual. Conferido pelo usuário no navegador (16/11/2026).

## Fase 6: Rodada real e fechamento

Rodar o agente com um modelo de verdade, documentar e atualizar o status. Esta fase gasta API: pedir confirmação antes de cada rodada.

Critérios de sucesso:

- [x] Com confirmação, rodar os 5 pedidos `tiny` com `MODEL_NAME=gpt-6-luna` pela rota do botão Processar pedido: 4 / 5 certos, 9,5 s por pedido. Errou o P-1004 (rotina). Conferido pela API.
- [x] Com confirmação, rodar os 25 pedidos com `gpt-6-luna`. Configuração final: 22 / 25 certos (rotina 13 / 14, difícil 6 / 6, manual 3 / 5), 6,8 s por pedido. Referência do notebook: 23 / 25 e 6,6 s. Rodadas intermediárias em `docs/STATUS.md`.
- [x] `README.md` curto, sem emojis, com os comandos para subir backend e dashboard no macOS e no Windows (PowerShell).
- [x] `docs/STATUS.md` atualizado com o que foi construído, como rodar e o resultado da rodada real.
- [x] Os hashes de `data/` e dos notebooks, anotados antes da fase 1, continuam iguais (a pasta não é um repositório git), e o conteúdo do `.env` não aparece em nenhum arquivo gravado.

---

## Decisões para revisar

1. **Política no prompt ou só pela ferramenta.** Resolvido: na amostra `tiny`, com a política só pela ferramenta, o agente errou o P-1004, que o notebook acertava. A política voltou para o prompt de sistema, lida pela API quando o agente é montado. A ferramenta `consultar_politica` continua disponível.
2. **SSE em vez de polling ou WebSocket.** O fluxo é só do servidor para a tela, e SSE resolve com menos código. 
3. **Pedido sem decisão volta para aguardando.** O `DASHBOARD.md` não diz o que fazer quando o agente falha. Proposta: grava um passo `erro` e o pedido pode ser processado de novo. No resultado, conta só os decididos, e a tela mostra quantos ficaram sem decisão.
4. **Um pedido por vez.** Processar a fila roda os pedidos em sequência, para os passos ficarem legíveis e para evitar limite de requisições.
5. **Modelo falso para conferir no navegador.** `MODEL_NAME=falso` permite testar a tela ao vivo sem gastar API. Ele não aparece no README como opção de uso real.
6. **Pedido na mensagem e só duas ferramentas.** Com o pedido buscado por ferramenta, o agente ficou em 20 / 25 e 10,1 s. Com o pedido na mensagem, mas ainda com as quatro ferramentas, ficou em 21 / 25 e 9,0 s, porque continuava chamando `consultar_pedido` e `consultar_politica`. Com o pedido na mensagem e só `consultar_funcionario` e `registrar_decisao`, como no notebook, ficou em 22 / 25 e 6,8 s. O agente continua acessando pedidos e funcionários só pela API.
7. **Conferência no navegador.** A automação do Chrome está ligada num navegador em outra máquina (Windows), que não alcança o `127.0.0.1` deste computador. O usuário conferiu os critérios de tela no navegador local.
