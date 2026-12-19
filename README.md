# Detecção de fraude em transações de cartão de crédito

Projeto do Desafio de Projeto "Detecção de Anomalias em Transações em Python", da DIO, com a Expert Isadora Ferrão. O objetivo é treinar modelos que encontrem fraudes em transações reais de cartão de crédito, num cenário em que só 0,17% dos casos são fraude e a acurácia não serve como medida de qualidade.

## Conteúdo do repositório

| Arquivo | Descrição |
|---|---|
| `deteccao_fraude_cartao_credito.ipynb` | Notebook completo, com as saídas salvas (tabelas e curvas) |
| `requirements.txt` | Bibliotecas usadas |
| `README.md` | Este documento |

A base de dados não está no repositório. O notebook a lê direto do link público, porque o arquivo passa do limite de 100 MB do GitHub:

```
https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv
```

## Como executar

O caminho mais simples é abrir o notebook no Google Colab e rodar todas as células. Para rodar localmente:

```
pip install -r requirements.txt
jupyter notebook deteccao_fraude_cartao_credito.ipynb
```

As saídas salvas no notebook vieram de uma execução com Python 3.12, scikit-learn 1.9.1, XGBoost 3.4.1, SHAP 0.54.1 e imbalanced-learn 0.14.2, com semente fixa (`random_state=42`). Em outra versão das bibliotecas, os números podem variar um pouco.

## 1. O problema e por que o desbalanceamento muda a avaliação

A base tem 284.807 transações de clientes europeus, das quais 492 são fraudes (0,173%). As variáveis V1 a V28 passaram por PCA para proteger a privacidade, Time marca o momento da transação, Amount o valor e Class a resposta (1 para fraude, 0 para normal).

Com uma classe tão rara, um modelo que responde "não é fraude" para tudo acerta mais de 99,8% e não encontra nenhuma fraude. Rodei exatamente esse modelo no notebook: acurácia de 0,9983 e recall da fraude igual a zero. Por isso a avaliação ficou concentrada na classe de fraude:

- **Recall:** das fraudes reais, quantas o modelo encontrou.
- **Precisão:** das transações marcadas como fraude, quantas eram mesmo fraude.
- **F1:** equilíbrio entre as duas.
- **Curva de precisão e recall:** a mais indicada para dados desbalanceados, porque ignora o enorme volume de transações normais.

## 2. Preparação dos dados

- A base não tem valores nulos. Há 1.081 linhas duplicadas, que mantive (ver limitações).
- Criei `Amount_log` com `np.log1p`, porque o valor tem cauda muito longa, e retirei o `Amount` original.
- Separei treino (75%, 213.605 transações) e teste (25%, 71.202 transações) com `stratify`, mantendo 0,1727% de fraudes nos dois. O teste tem 123 fraudes.
- Ajustei o `StandardScaler` só com o treino e depois o apliquei ao teste, para não vazar informação. Na etapa de ajuste, o scaler passou para dentro de um `Pipeline`, que o reajusta a cada rodada da validação cruzada.

## 3. Comparação entre os modelos

Todos os números abaixo são da classe de fraude, medidos no conjunto de teste, com limiar de 0,5 (exceto onde indicado).

| Modelo | Recall | Precisão | F1 | PR AUC |
|---|---|---|---|---|
| Regressão logística (baseline) | 0,634 | 0,848 | 0,726 | 0,716 |
| Random Forest (`class_weight="balanced"`) | 0,756 | 0,939 | 0,838 | 0,847 |
| XGBoost (`scale_pos_weight`) | 0,837 | 0,691 | 0,757 | 0,844 |
| XGBoost ajustado com GridSearchCV | 0,845 | 0,619 | 0,715 | 0,832 |
| XGBoost ajustado, limiar 0,3 | 0,870 | 0,455 | 0,598 | 0,832 |

Leitura dos resultados:

- O XGBoost encontra mais fraudes, mas marca mais transações normais por engano. O Random Forest é mais conservador: perde mais fraudes, porém quase tudo que ele marca é fraude de verdade. Foi o melhor em precisão, F1 e área sob a curva de precisão e recall.
- A ROC AUC engana neste problema. A regressão logística tem ROC AUC de 0,961, parece ótima, e é o modelo mais fraco na fraude.
- O GridSearchCV foi escolhido pelo recall, como pede o desafio. O efeito colateral é que ele empurrou o XGBoost para o maior peso de fraude, o que melhorou o recall e piorou a precisão e o F1 em relação ao XGBoost inicial.

Não há um vencedor único. Se o custo de deixar passar uma fraude pesar mais, o XGBoost ajustado é a melhor opção. Se o custo de investigar alertas falsos pesar, o Random Forest é a mais equilibrada.

## 4. Limiar de decisão e o que o SHAP mostrou

**Limiar.** Escolhi 0,3, o valor sugerido no desafio, mas conferi o efeito antes. Na validação cruzada do treino, baixar de 0,5 para 0,3 subiu o recall em menos de um ponto percentual e derrubou a precisão em cerca de dez. No teste:

| Limiar | Fraudes detectadas | Fraudes perdidas | Alarmes falsos |
|---|---|---|---|
| 0,5 | 104 | 19 | 64 |
| 0,3 | 107 | 16 | 128 |

Baixar o limiar rendeu 3 fraudes a mais ao custo de 64 alarmes falsos adicionais. O XGBoost treinado com peso alto para a fraude já produz probabilidades extremas, então poucas transações ficam entre 0,3 e 0,5. Mantive o 0,3 por ser defensável quando perder uma fraude custa mais que revisar um alerta, mas o 0,5 é uma alternativa igualmente razoável. A decisão é de negócio.

**SHAP.** As variáveis de maior impacto no XGBoost ajustado foram V14, V4, V12 e V10. Valores baixos de V14, V12 e V10 e valores altos de V4 empurram a transação para fraude. Como V1 a V28 vêm de PCA, não é possível traduzir cada uma para uma linguagem de negócio, mas o SHAP indica quais componentes investigar. O notebook também traz a explicação de uma fraude detectada (probabilidade estimada de 0,986) e de uma fraude que passou despercebida (0,002), o que mostra onde o modelo ainda é cego. A variável Time aparece entre as mais relevantes, e eu a trataria com cautela, porque a base cobre apenas dois dias.

## 5. O que mudei em relação ao que a Expert fez

- Levei o **XGBoost** para o `Pipeline` e o `GridSearchCV` e acrescentei a `pr_auc` como segunda métrica de acompanhamento, para não escolher só pelo recall sem ver o custo na precisão.
- Escolhi o limiar com **previsões de validação cruzada no treino** e deixei o teste só para a avaliação final, evitando ajustar o limiar olhando a prova.
- Testei **undersampling e oversampling (SMOTE)** com a regressão logística, usando o `Pipeline` do imbalanced-learn para reamostrar apenas o treino. As três técnicas (incluindo `class_weight="balanced"`) levaram o recall de 0,63 para cerca de 0,89, mas a precisão caiu de 0,85 para algo entre 0,04 e 0,06. Para esse modelo, reamostrar não compensou.
- Expliquei com SHAP não só o comportamento geral, mas também uma decisão individual correta e um erro do modelo.

## Limitações

- O teste tem só 123 fraudes, então as métricas variam bastante conforme a divisão dos dados.
- As 1.081 linhas duplicadas não foram removidas. Cópias iguais em treino e teste podem deixar os números um pouco otimistas.
- A busca de hiperparâmetros foi pequena de propósito (8 combinações, 3 dobras).
- As variáveis anonimizadas limitam a interpretação em termos de negócio.

## Próximos passos

Ampliar a busca de hiperparâmetros, levar o Random Forest para o `Pipeline` com ajuste de limiar, criar variáveis de comportamento ao longo do tempo (como transações em sequência) e testar outros algoritmos de classificação.
