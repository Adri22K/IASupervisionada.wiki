## O que é?

A Árvore de Decisão é um algoritmo que representa decisões por meio de uma estrutura semelhante a uma árvore.

Ela possui elementos como:

* nó de decisão;
* ramificações;
* folhas.

# 🌳 Exemplo conceitual

```text
                 ☁️ Nuvens altas?
                  /          \
                SIM          NÃO
                 │             │
                 ▼             ▼
          💧 Umidade > 70%?   🌡️ Temperatura?
             /      \          /       \
           SIM      NÃO      BAIXA     ALTA
            │         │        │         │
            ▼         ▼        ▼         ▼
       🌧️ CHUVA   ☀️ NÃO    🌧️ CHUVA  ☀️ NÃO

```

O modelo percorre a árvore de acordo com as características dos dados até chegar a uma decisão.

# 🔎 Elementos

* Nó: representa uma condição.

* Ramificação: representa uma possível resposta à condição.

* Folha: representa o resultado final.


# 💡 Por que utilizar?

A estrutura da árvore permite representar decisões de maneira visual, facilitando a compreensão do processo de classificação.