
# Detecção de Fraudes em Cartões de Crédito com Redes Neurais

## Descrição do Projeto

Este projeto teve como objetivo desenvolver e avaliar modelos de rede neural para detecção de fraudes em transações de cartões de crédito. A proposta foi investigar o desempenho de um modelo baseline em comparação com modelos otimizados a partir de técnicas de ajuste de hiperparâmetros, analisando o impacto positivo e negativo das mudanças nos resultados.

## Objetivos

* Treinar um modelo de rede neural para detecção de fraudes em cartões de crédito.
* Calcular métricas de desempenho: **Accuracy, Precision, Recall, F1-score e AUC-ROC**.
* Aplicar **Grid Search** e **Random Search** para otimização de hiperparâmetros.
* Comparar o desempenho do modelo baseline com os modelos otimizados.
* Discutir os impactos positivos e negativos do aumento do recall em detrimento da precisão.

## Metodologia

1. **Pré-processamento dos dados**

   * Normalização das variáveis numéricas.
   * Divisão em conjuntos de treino, validação e teste.
   * Aplicação do **SMOTE** apenas nos dados de treino para balancear as classes.

2. **Modelo Baseline**

   * Rede neural com parâmetros definidos manualmente (camadas ocultas, neurônios, função de ativação, dropout, regularização L2).
   * Avaliação em validação e teste.

3. **Otimização de Hiperparâmetros**

   * Definição de espaço de busca para: número de camadas ocultas, unidades, dropout, taxa de aprendizado, regularização e função de ativação.
   * Aplicação de **Grid Search** e **Random Search**.
   * Seleção do melhor modelo para reentreinamento e avaliação final.

4. **Comparação e Análise**

   * Comparação entre baseline e modelo otimizado utilizando métricas no conjunto de teste.
   * Análise de impacto positivo (maior recall, menos fraudes não detectadas) e negativo (mais falsos positivos, bloqueios indevidos).

## Resultados

* O **baseline** apresentou melhor equilíbrio entre **precision** e **recall**, resultando em um F1-score superior.
* O **modelo otimizado** alcançou maior **recall**, reduzindo falsos negativos, mas gerou uma queda significativa na precisão.
* A escolha do modelo depende da estratégia:

  * Se o objetivo é **equilíbrio**, o baseline é mais indicado.
  * Se o objetivo é **máximo recall**, mesmo com mais falsos positivos, o modelo otimizado pode ser preferível.

## Impactos Identificados

* **Positivo:** maior recall significa detectar mais fraudes, reduzindo prejuízos financeiros.
* **Negativo:** maior número de falsos positivos pode gerar bloqueios indevidos e impactar a experiência do cliente.

## Tecnologias Utilizadas

* **Python**
* **TensorFlow / Keras**
* **scikit-learn**
* **pandas, numpy, matplotlib, seaborn**

## Próximos Passos

* Ajustar o **limiar de decisão** para melhorar a relação entre recall e precisão.
* Explorar a **curva Precision-Recall** como métrica mais adequada para dados desbalanceados.
* Testar métodos **ensemble** e técnicas avançadas de regularização.

