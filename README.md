# Previsão do Consumo de Eletricidade em Habitações

## Sobre o projeto

Este projeto foi desenvolvido no âmbito da unidade curricular de Aprendizagem Automática (AA) do Instituto Politécnico de Bragança (IPB), no ano letivo de 2026/2027.

O objetivo consiste em desenvolver um modelo de aprendizagem automática capaz de prever o consumo mensal de eletricidade em habitações, considerando características habitacionais, condições ambientais e hábitos de utilização.

## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Conjuntos de dados

| Ficheiro | Registos | Finalidade |
|---|---:|---|
| `dataset.csv` | 70.000 | Treino e avaliação do modelo |
| `just_features.csv` | 30.000 | Previsão do consumo de eletricidade |

A variável alvo é `consumo_kwh`, que representa o consumo mensal de eletricidade em quilowatt-hora (kWh).

## Metodologia

O desenvolvimento do projeto encontra-se dividido nas seguintes etapas:

1. Carregamento dos conjuntos de dados.
2. Análise exploratória dos dados.
3. Identificação e tratamento de valores inválidos.
4. Identificação e tratamento de valores extremos.
5. Separação dos conjuntos de treino e teste.
6. Imputação de valores em falta.
7. Normalização dos dados.
8. Desenvolvimento do modelo de regressão KNN.
9. Otimização dos hiperparâmetros.
10. Avaliação do desempenho através da métrica R².
11. Análise da importância dos atributos.
12. Geração das previsões finais.

## Estado do desenvolvimento

- [x] Carregamento dos dados
- [x] Análise exploratória
- [x] Tratamento de valores inválidos
- [x] Tratamento de valores extremos
- [x] Separação dos dados
- [x] Imputação de valores em falta
- [ ] Normalização dos dados
- [ ] Treino do modelo
- [ ] Otimização dos hiperparâmetros
- [ ] Avaliação do desempenho
- [ ] Análise da importância dos atributos
- [ ] Geração das previsões finais

## Contexto académico

**Instituição:** Instituto Politécnico de Bragança (IPB)

**Unidade curricular:** Aprendizagem Automática

**Ano letivo:** 2026/2027

Projeto desenvolvido para fins académicos.