# Dashboard de reembolsos

Do gerente do financeiro da Rota Certa.

## O que queremos

Hoje o agente decide os pedidos dentro de um notebook. Queremos uma tela onde o time do financeiro veja a fila, dispare o agente e acompanhe cada decisão.

## O que o time precisa ver

- **A fila:** os 25 pedidos com funcionário, cargo, cidade, valor solicitado e status: aguardando, processando ou decidido. Contagem de cada status no topo.
- **Cada pedido:** o relato, a viagem, os itens, os comprovantes e o cadastro do funcionário.
- **A decisão do agente:** aprovar, recusar ou encaminhar, o valor a reembolsar e a justificativa.
- **Os passos do agente:** cada chamada de ferramenta e a resposta final, aparecendo enquanto ele trabalha.
- **O resultado:** acerto contra o gabarito (decisão igual e valor a até R$ 1), geral e por dificuldade, e o tempo médio por pedido.
- **Atualização ao vivo:** a fila, os contadores e o resultado se atualizam sozinhos enquanto o agente processa, sem recarregar a página.

## O que o time precisa fazer

- Processar um pedido com um botão na tela do pedido.
- Processar todos os pedidos aguardando com um botão na fila.
- Recomeçar a fila: todos os pedidos de volta para aguardando.

## Regras

- O agente decide pela política (`data/politica_despesas.md`), como nos notebooks.
- O agente acessa pedidos e funcionários só pela API do backend.
- O agente nunca vê `data/evals/`. Só a tela de resultado compara com o gabarito.
- Um pedido decidido não é decidido de novo, a não ser que a fila seja recomeçada.
- Valores em reais.

## Fora do escopo

- Manual interno no prompt do agente
- Login
- Pagamentos reais
- Comparar vários modelos na mesma tela
