Nesta página vocês podem colocar o código utilizado no projeto.

```python

from sklearn.tree import DecisionTreeClassifier

modelo = DecisionTreeClassifier()

modelo.fit(X_train, y_train)

previsoes = modelo.predict(X_test)

```

# 🔎 Entendendo o código

* Importação <br>

`from sklearn.tree import DecisionTreeClassifier` <br> 
Importamos o algoritmo de Árvore de Decisão para classificação. 

* Criação do modelo <br>
`modelo = DecisionTreeClassifier()` <br>

Criamos uma instância do modelo. <br>

> Treinamento <br>

`modelo.fit(X_train, y_train)` <br>

O modelo recebe os dados de treinamento.<br>

> Previsão <br>

`previsoes = modelo.predict(X_test)` <br>

O modelo utiliza o que aprendeu para gerar previsões para novos dados.

