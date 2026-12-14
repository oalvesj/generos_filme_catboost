# Classificacao Multirrotulo de Generos de Filme com CatBoost

Modelo de classificacao multirrotulo para prever os generos de um filme (acao, comedia e romance), que podem coexistir no mesmo filme, usando o algoritmo CatBoost sobre um dataset sintetico de 2000 filmes. Feito em Python.

## Dataset

2000 registros de filmes, sem valores ausentes. Cada filme pode pertencer a mais de um genero ao mesmo tempo (problema multirrotulo).

Features: duracao, quantidade de elenco, presenca de estrelas conhecidas, numero de explosoes, estilo musical, fama do diretor, densidade de dialogos, presenca de cenas romanticas, nivel de humor e nivel de violencia.

Targets: `is_action`, `is_comedy`, `is_romance` (binarios, podendo coexistir).

## Etapas

- Analise exploratoria: distribuicao dos generos e co-ocorrencia entre eles
- Preparacao: separacao de features e rotulos (o CatBoost trata as categoricas nativamente via cat_features, sem codificacao manual)
- Treinamento do CatBoost multirrotulo com a funcao de perda MultiLogloss
- Avaliacao com metricas proprias de multirrotulo (Hamming loss, subset accuracy, F1 micro/macro) e desempenho por genero

## Resultados

| Metrica | Valor |
| --- | --- |
| Subset accuracy | 0,888 |
| F1-score (micro) | 0,928 |
| F1-score (macro) | 0,927 |
| Hamming loss | 0,039 |

Desempenho por genero:

| Genero | F1 | AUC |
| --- | --- | --- |
| is_action | 0,938 | 0,980 |
| is_comedy | 0,937 | 0,983 |
| is_romance | 0,906 | 0,974 |

O modelo acerta os tres rotulos ao mesmo tempo em quase 9 de cada 10 filmes. Acao e comedia tiveram os melhores resultados; romance ficou um pouco abaixo por ser a classe menos frequente. Uma vantagem do CatBoost e tratar as variaveis categoricas (estilo musical e fama do diretor) nativamente, sem necessidade de codificacao.

## Tecnologias

- Python 3
- Pandas, NumPy
- Matplotlib, Seaborn
- CatBoost
- scikit-learn (metricas e split)
- Jupyter Notebook

## Como rodar

1. Instale as dependencias:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn catboost
```

2. Abra o notebook `generos_filme_catboost.ipynb`, selecione o kernel Python e execute todas as celulas. O arquivo `movies.csv` precisa estar na mesma pasta.
