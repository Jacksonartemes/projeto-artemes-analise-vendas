# Projeto ARTEMES — Análise de Vendas

**Integrantes:** Jackson Carlos Boaes Abreu e Lucas Moreira.

## Objetivo
Analisar uma base didática de vendas para calcular indicadores, comparar categorias e regiões, acompanhar faturamento mensal e testar uma hipótese sobre valor médio por tipo de cliente.

## Base de dados
`dados/base_vendas_original.csv`: 600 pedidos de uma loja fictícia entre janeiro e dezembro de 2025. **Dados sintéticos para fins educacionais; não representam uma empresa real.** O CSV é a base original do projeto.

## Perguntas
1. Qual o faturamento total e o valor médio por pedido?
2. Quais categorias e regiões mais contribuem para o faturamento?
3. Como o faturamento varia ao longo dos meses?
4. Quais formas de pagamento são mais utilizadas?
5. O valor médio dos pedidos difere entre clientes novos e recorrentes?

## Estrutura
- `dados/base_vendas_original.csv` — base original
- `analise_vendas.ipynb` — notebook Python comentado
- `README.md` — documentação
- `requirements.txt` — dependências

## Como executar
Na raiz do projeto, instale `pip install -r requirements.txt` e abra `analise_vendas.ipynb` no Jupyter ou Google Colab. Execute as células em ordem.

## Método
Inspeção e validação, estatística descritiva, agrupamentos, gráficos e teste t de Welch para comparar valores de venda entre clientes novos e recorrentes (α=0,05).

## Limitação
Por serem dados sintéticos, os resultados demonstram o método e não constituem evidências sobre uma empresa real.
