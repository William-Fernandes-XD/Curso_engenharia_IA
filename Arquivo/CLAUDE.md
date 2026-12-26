# Lab Reembolso

## Contexto

Laboratório prático. LLMs e um agente decidem 25 pedidos de reembolso de viagem da Rota Certa Consultoria (empresa fictícia) e as respostas são comparadas com o gabarito do financeiro.

Hoje o projeto é feito de notebooks Jupyter. A próxima entrega é um dashboard com FastAPI e React que mostra o processamento dos pedidos.

O usuário pode estar no macOS ou no Windows (PowerShell). Dê comandos que funcionem no sistema dele.

## Leia antes de planejar ou mudar qualquer coisa

1. `docs/NEGOCIO.md`: o problema e as regras de decisão
2. `docs/DASHBOARD.md`: o que o dashboard precisa fazer
3. `docs/STACK.md`: bibliotecas, modelos e chaves
4. `docs/PADROES.md`: código, texto e visual
5. `docs/PROCESSO.md`: como planejar, construir e conferir
6. `docs/STATUS.md`: o que existe hoje e como rodar

## Pastas e arquivos

- `lab_reembolso_free.ipynb`, `lab_reembolso.ipynb`, `lab_reembolso_openai_luna.ipynb`: os notebooks do lab (referência da lógica de decisão)
- `data/`: política, manual, funcionários e pedidos
- `data/evals/`: o gabarito
- `backend/`, `agente/`, `dashboard/`: o dashboard, quando for construído
- `proposta_projeto.md` e `apresentacao_langchain.md`: material de apoio
- `commands.txt` e `requirements.txt`: ambiente Python

## Regras

- O agente nunca vê `data/evals/`. O gabarito só serve para conferir.
- O manual interno (`data/manual_financeiro.md`) fica fora do prompt do agente.
- Não altere os dados em `data/` sem pedido explícito.
- Não mexa nos notebooks ao construir o dashboard.
- Nunca mostre nem grave o conteúdo do `.env`.
