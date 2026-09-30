# Classificação

### 📧 Exemplo de classificação

Um modelo recebe um e-mail e precisa determinar a qual categoria ele pertence.

```text
              📧 E-mail
                  │
                  ▼
        🤖 Modelo de classificação
                  │
                  ▼
          ┌───────┴───────┐
          ▼               ▼
       🟢 SPAM       🔵 NÃO SPAM

```

Outros exemplos:

* fraude / não fraude;
* aprovado / reprovado;
* cliente adimplente / inadimplente;
* doença / ausência de doença.


# 📈 Regressão

Na regressão, o objetivo é prever um valor numérico.

```text

Exemplo:
Características do imóvel
          ↓
        Modelo
          ↓
Preço estimado

```

Exemplos:

* preço de um imóvel;
* temperatura;
* demanda;
* consumo;
* faturamento.

# ⚖️ Comparação


| Classificação	| Regressão |
|--|--|
| Resultado categórico	| Resultado numérico |
| Classes |	Valores |
| Spam / Não Spam |	Preço |
| Fraude / Não Fraude |	Temperatura |
| Aprovado / Reprovado	| Demanda |
