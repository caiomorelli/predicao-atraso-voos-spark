# Predição de Atraso de Voos com PySpark

Pipeline de *machine learning* distribuído, construído em **Apache Spark (PySpark)**, para estimar a probabilidade de atraso na partida de voos domésticos dos Estados Unidos a partir de uma base de **~61,5 milhões de registros (2009–2018, ≈7 GB)**.

Projeto final da disciplina **Big Data e Computação em Nuvem** do Programa Avançado em Data Science e Decisão (PADS) — Insper.

## Contexto

Prever atrasos de voos permite ações operacionais concretas: comunicação preventiva ao passageiro, remanejamento de aeronaves e tripulações e redistribuição de portões e *slots*. O desafio técnico é processar dezenas de milhões de registros de forma eficiente — daí o uso de Spark em vez de Pandas.

## Dados

- **Fonte:** Airline Delay and Cancellation Data (2009–2018), do *Bureau of Transportation Statistics* (BTS), via Kaggle.
- **Volume:** ~61,5 milhões de voos, em 10 arquivos anuais (≈7 GB).
- **Variável alvo:** atraso na partida (base com ~19% de voos atrasados).

> Os dados brutos **não** estão neste repositório por causa do tamanho e da licença. Baixe direto da [fonte no Kaggle](https://www.kaggle.com/datasets/yuanyuwendymu/airline-delay-and-cancellation-data-2009-2018).

## Stack técnica

`PySpark` · `Spark ML` · `Spark SQL` · `Parquet` — processamento distribuído do início ao fim (leitura, transformação, treino e avaliação).

## Etapas do pipeline

1. **Ingestão e limpeza** dos 10 arquivos anuais em Spark; tratamento de *missing values* e de voos cancelados/desviados.
2. **Feature engineering:** atributos temporais (hora, dia da semana, mês), combinações região × região dos EUA, indicador de clima (*Snow Belt*) e proxy de congestionamento.
3. **Checkpoints em Parquet** para persistir estágios intermediários e acelerar reprocessamentos.
4. **Análise exploratória:** distribuição das preditoras, taxa de atraso por variável, *heatmap* de atraso por hora × dia da semana, concentração de aeroportos.
5. **Modelagem:** *train/test split*, pipeline de pré-processamento com *encoding* compartilhado, e comparação entre **Regressão Logística** e **Random Forest** com `CrossValidator`.
6. **Avaliação:** otimização de *threshold* por modelo, matrizes de confusão no ponto ótimo e análise de interpretabilidade das features.

## Resultados

| Modelo | AUC-PR | F1 (atraso) |
|---|---|---|
| **Regressão Logística** | **0,30** | **0,378** |
| Random Forest | 0,29 | 0,361 |

O poder preditivo é modesto (AUC-PR ~0,30 sobre uma base com ~19% de atrasos), o que é esperado dado o conjunto de features disponível. O fator dominante em ambos os modelos é a **hora de partida**, seguida de mês e companhia aérea — voos de fim de tarde e noite concentram o risco.

**Próximos passos:** incorporar histórico recente de atraso (por companhia, rota e aeroporto), ampliar o *grid* da Random Forest, testar *boosting* (XGBoost) e tratar o desbalanceamento com pesos de classe.

## Autores

Trabalho em grupo do PADS/Insper: Alisson Moriyasu, **Caio Morelli**, Gustavo Jurema e Jacqueline Marques.

## Como abrir

O notebook [`airline_delay_projeto_VF.ipynb`](airline_delay_projeto_VF.ipynb) contém todo o código, as visualizações e as saídas já renderizadas — dá para lê-lo direto aqui no GitHub, sem executar.
