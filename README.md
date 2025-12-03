# Regressão Múltipla – Predição e Análise Estatística

## Descrição do Projeto
Este projeto aplica **Regressão Linear Múltipla** para analisar relações entre variáveis quantitativas e prever um resultado contínuo.  
O foco está em **validar estatisticamente o modelo**, interpretar coeficientes e garantir a aderência aos pressupostos clássicos da regressão.

### Objetivo
- Construir um modelo de **regressão múltipla**.
- Avaliar significância dos coeficientes, p-values, R² e métricas de erro.
- Verificar pressupostos fundamentais, como:
  - Normalidade dos resíduos  
  - Homocedasticidade  
  - Linearidade  
  - Independência dos erros  
- Gerar insights que possam apoiar decisões de negócio.

---

## Etapas do Projeto

### 1. Importação e Tratamento dos Dados
- Carregamento do dataset.
- Verificação de valores ausentes.
- Tratamento de colunas e padronização dos tipos.

### 2. Análise Exploratória (EDA)
- Estatísticas descritivas.
- Avaliação de correlações.
- Detecção de outliers e distribuição das variáveis.

### 3. Pré-Processamento
- Aplicação de transformações (log, Box‑Cox, StandardScaler) quando necessário.
- Detecção e correção de multicolinearidade (VIF).

### 4. Construção do Modelo
- Uso de `statsmodels.api.OLS`.
- Avaliação de significância dos coeficientes.
- Interpretação da tabela de resultados do modelo.

### 5. Avaliação de Pressupostos
Inclui:
- Teste de normalidade dos resíduos (Shapiro-Wilk).
- Teste de homocedasticidade (Breusch-Pagan).
- Plot de resíduos vs. valores ajustados.
- QQ‑Plot.
- Análise de influências (Cook's Distance).

### 6. Ajuste Final e Conclusões
- Revisão das variáveis significativas.
- Comparação entre modelos transformados.
- Conclusões sobre força explicativa e erros do modelo.

---

## Principais Bibliotecas Utilizadas

```bash
pandas
numpy
matplotlib
seaborn
scipy
statsmodels
scikit-learn
```

---

## Contato
E-mail: thiago.a.v.souza@gmail.com  
LinkedIn: https://www.linkedin.com/in/thiagoavsouza/
