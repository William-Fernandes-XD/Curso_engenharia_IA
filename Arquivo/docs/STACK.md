# Stack

## Dashboard

- `backend/`: FastAPI e SQLite (`reembolso.db` na raiz, criado a partir de `data/`). Cada rota tem `operation_id` e docstring de uma linha.
- `agente/`: o agente com `create_agent` do LangChain e `langchain-openai`. Ferramentas chamam a API do backend: consultar pedido, consultar funcionário, consultar a política, registrar a decisão e registrar cada passo.
- `dashboard/`: React, Vite e TypeScript em modo strict.

## Modelos

- Padrão: `gpt-6-luna` pela OpenAI com `reasoning_effort="low"` (`OPENAI_API_KEY`).
- Gratuito: `openrouter/free` pelo OpenRouter (`OPENROUTER_API_KEY`).
- A variável `MODEL_NAME` no `.env` escolhe o modelo.

## Ambiente

- Python com `.venv` e `pip install -r requirements.txt` (ver `commands.txt`). Novas bibliotecas entram no `requirements.txt`.
- Node com `npm install` dentro de `dashboard/`.
- Notebooks: Jupyter no VS Code, com `openai`, `pandas`, `plotly` e Pydantic.
