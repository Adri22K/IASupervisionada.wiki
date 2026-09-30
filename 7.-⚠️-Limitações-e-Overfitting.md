Apesar de serem úteis, modelos de aprendizado supervisionado possuem limitações.

# 📌 Qualidade dos dados

A qualidade dos dados utilizados no treinamento influencia diretamente o aprendizado do modelo.
Dados incompletos, inconsistentes ou inadequados podem prejudicar os resultados.

# 📌 Overfitting

O overfitting, ou sobreajuste, ocorre quando o modelo se adapta excessivamente aos dados utilizados no treinamento.

Em vez de aprender padrões que possam ser generalizados, o modelo pode acabar ficando muito ajustado aos exemplos utilizados.

```text
                 Dados
                   ↓
              Treinamento
                   ↓
             ┌───────────┐
             │   Modelo  │
             └───────────┘
              ↙         ↘
        Boa generalização   Overfitting

```

# ⚠️ Consequência

Um modelo que apresenta bom desempenho nos dados de treinamento pode apresentar desempenho inferior quando recebe dados novos.