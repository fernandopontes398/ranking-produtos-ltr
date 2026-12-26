# Ranking de Produtos com Learning to Rank

## Sobre o projeto

Este projeto foi desenvolvido como parte de um desafio de ranking de produtos. O objetivo é construir um modelo capaz de ordenar produtos de acordo com sua relevância para uma determinada busca.

Em vez de apenas classificar produtos individualmente, o modelo aprende a organizar os resultados de cada consulta, priorizando os produtos mais relevantes.

## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- LightGBM
- Scikit-learn
- Jupyter Notebook

## Metodologia

O desenvolvimento foi dividido em etapas:

1. Análise e preparação dos dados.
2. Integração das informações de busca com o catálogo de produtos.
3. Engenharia de atributos (*Feature Engineering*), criando características para medir a relação entre a consulta e o produto.
4. Separação dos dados em treino e validação, agrupando por consulta (`query_id`).
5. Treinamento de um modelo LightGBM Ranker utilizando a abordagem LambdaRank.
6. Avaliação dos resultados utilizando a métrica NDCG@10.

## Resultado

O melhor experimento alcançou:

- **NDCG@10: 0.7824**
- **Consultas avaliadas: 288**

O resultado corresponde à avaliação no conjunto de validação.

## Estrutura do projeto

```text
ranking-produtos-ltr/
├── README.md
├── notebooks/
│   └── ranking_produtos.ipynb
└── requirements.txt
```

## Como executar

O notebook foi desenvolvido para execução no Kaggle, utilizando os dados disponibilizados pela competição.

Para reproduzir o experimento, é necessário ter acesso aos dados da competição e executar o notebook em um ambiente com as dependências instaladas.

## Autor

[GitHub](https://github.com/fernandopontes398)
