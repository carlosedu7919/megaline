# 📱 Projeto Megaline — Recomendação de Planos de Telefonia

## 🎯 Objetivo
A operadora **Megaline** deseja otimizar suas estratégias de venda e retenção de clientes.  
O objetivo do projeto é **analisar o comportamento dos usuários** e **identificar qual plano (Smart ou Ultra)** é o mais adequado para cada cliente, com base nos dados de uso.  
Para isso, foi criado um **modelo de machine learning** capaz de **prever o plano ideal** de acordo com o perfil de consumo.

---

## 📂 Dados Utilizados
O conjunto de dados contém informações sobre o uso mensal de cada cliente:

- `calls` — número de minutos de ligações realizadas;  
- `messages` — quantidade de mensagens enviadas;  
- `mb_used` — volume de dados consumido em megabytes;  
- `plan` — plano atual (Smart ou Ultra);  
- `revenue` — receita mensal gerada pelo cliente.

---

## 🧹 Etapas de Preparação dos Dados
- Carregamento e verificação inicial dos dados;  
- Correção de tipos de variáveis e tratamento de valores ausentes;  
- Análise descritiva e identificação de outliers;  
- Criação de variáveis relevantes para o modelo;  
- Divisão dos dados em **treino** e **teste**;  
- Padronização dos dados numéricos.

---

## 🔍 Análise Exploratória de Dados (AED)
Durante a análise, foram observados os seguintes pontos principais:
- Clientes do plano **Ultra** costumam ter **maior consumo de dados e minutos**;  
- Clientes do plano **Smart** enviam mais mensagens, mas geram menor receita;  
- A distribuição da receita mensal mostra uma clara diferença entre os dois planos;  
- Padrões de uso ajudam a **distinguir o perfil de cada tipo de cliente**.

Gráficos e estatísticas descritivas foram utilizados para reforçar essas observações.

---

## 🤖 Modelagem
Três modelos de classificação foram testados:

1. **Árvore de Decisão**  
2. **Random Forest**  
3. **Regressão Logística**

A métrica de avaliação escolhida foi **acurácia**.  
Após testes e ajustes de hiperparâmetros, o modelo que apresentou melhor desempenho foi o **Random Forest**, com resultados consistentes entre os conjuntos de treino e teste.

---

## 📈 Resultados
O modelo final apresentou boa capacidade de generalização, com acurácia satisfatória na predição do plano mais adequado.  
Isso demonstra que é possível **automatizar a recomendação de planos** de acordo com o perfil de uso de cada cliente.

---

## 💡 Conclusão
O projeto **Megaline** mostrou que o uso de **modelos de machine learning** pode trazer ganhos reais para empresas de telecomunicação, permitindo:
- **Segmentação de clientes mais precisa**;  
- **Recomendações personalizadas** de planos;  
- **Aumento na satisfação e retenção** de clientes.  

Além de apresentar uma solução prática e eficiente, o projeto também reforça a importância da **análise de dados aplicada a decisões de negócio**.

---

## ⚙️ Principais Bibliotecas Utilizadas
```python
pandas
numpy
matplotlib
seaborn
scikit-learn

---

## 👨‍💻 Autor

**Carlos Eduardo Rosa**  
Cientista de Dados | Florianópolis, SC – Brasil  
📧 carlosedu7919@gmail.com  
🌐 [github.com/carlosedu7919](https://github.com/carlosedu7919)



