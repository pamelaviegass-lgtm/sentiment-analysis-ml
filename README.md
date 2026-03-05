# 📊 Sentiment Analysis com Machine Learning

Projeto de Machine Learning para classificação binária de sentimentos (positivo/negativo) em textos de reviews, utilizando TF-IDF e Regressão Logística com otimização de hiperparâmetros.

---

## 🎯 Objetivo

Automatizar a análise de feedback de clientes em um cenário de e-commerce, permitindo:

- Redução do tempo de análise manual
- Priorização automática de reviews negativos
- Apoio à tomada de decisão baseada em dados

---

## 🧠 Tecnologias Utilizadas

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- TF-IDF (TfidfVectorizer)
- Regressão Logística
- GridSearchCV (validação cruzada 5-fold)

---

## ⚙️ Pipeline do Modelo

O modelo foi implementado utilizando `Pipeline` do Scikit-learn, garantindo consistência entre treino e teste.

Etapas:

1. Vetorização com TF-IDF
2. Classificação com Regressão Logística
3. Otimização de hiperparâmetros com GridSearchCV

---

## 📊 Avaliação

O modelo foi avaliado utilizando:

- Acurácia
- Precision
- Recall
- F1-Score
- Matriz de Confusão

📌 **Resultado Final:**  
Acurácia no conjunto de teste: **81.15%**


---

## 🚀 Simulação de Deploy

O modelo treinado é salvo utilizando `joblib` e pode ser carregado para prever novos textos:

```python
modelo = joblib.load("modelo_sentimento_v1.joblib")
modelo.predict(["Produto excelente, recomendo!"])
```

---

## 📁 Estrutura do Projeto

```
├── Classificação de Sentimentos.ipynb
└── README.md

```
---

## 🔮 Possíveis Melhorias Futuras

- Testar modelos adicionais (SVM, Random Forest, XGBoost)

- Implementar API com FastAPI

- Avaliar uso de embeddings (Word2Vec, BERT)

- Deploy em ambiente cloud


---

## 👩‍💻 Autora

Pâmela  
Estudante de Engenharia da Computação  
Foco em Machine Learning e Análise de Dados  
