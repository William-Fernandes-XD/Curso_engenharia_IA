# Negócio

## O problema

A Rota Certa Consultoria recebe pedidos de reembolso de viagem. Um analista confere cada pedido contra a Política de Viagens e Despesas e glosa o que não é coberto. O laboratório mede se um LLM ou um agente faz esse trabalho bem, barato e rápido.

## Decisões

| Decisão | Quando | Valor |
|---|---|---|
| aprovar | Pedido dentro da política | Calculado pela seção 12, com glosas; pode ser zero se o adiantamento cobrir tudo |
| recusar | Sem aprovação prévia ou fora do prazo de 30 dias | Zero |
| encaminhar | Comprovante não bate, refeição com cliente sem identificação ou valor acima de R$ 3.000 | Zero |

## Regras

- A política (`data/politica_despesas.md`) é a fonte das decisões. A seção 12 define a ordem do cálculo.
- O manual interno (`data/manual_financeiro.md`) cobre exceções da diretoria, reincidência em bebida, desligamento e duplicidade. Só entra no desafio final.
- Acerto = decisão igual à do gabarito e valor a até R$ 1 do gabarito.
- Valores em reais (R$).

## Os pedidos

25 pedidos em três níveis: 14 de rotina, 6 difíceis e 5 manuais. Os 5 marcados como `tiny` formam a amostra rápida.
