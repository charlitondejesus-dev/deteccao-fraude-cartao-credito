# Detecção de fraudes em transações de cartão de crédito

Projeto desenvolvido para o desafio de detecção de anomalias em transações com Python, da DIO. O trabalho utiliza uma base pública de transações de cartão de crédito para estudar e comparar modelos de classificação em um cenário de forte desbalanceamento entre operações legítimas e fraudulentas.

O objetivo não é apenas obter uma acurácia elevada. Em uma base na qual as fraudes representam uma parcela muito pequena dos registros, um classificador pode apresentar alta acurácia e, ainda assim, deixar de identificar muitas transações fraudulentas. Por esse motivo, a análise considera principalmente precisão, recall, F1-score e área sob a curva de precisão-recall.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `deteccao_fraude_cartao_credito.ipynb` | Notebook com exploração, preparação, treinamento, avaliação e explicabilidade |
| `README.md` | Descrição do problema, metodologia, instruções e limitações |
| `requirements.txt` | Bibliotecas necessárias para executar o projeto |

## Dados utilizados

A base de dados é disponibilizada publicamente neste endereço:

`https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv`

O notebook carrega os dados diretamente da URL. O arquivo CSV não é incluído no repositório.

As colunas `V1` a `V28` correspondem a componentes transformados por PCA. A variável `Time` representa o tempo decorrido desde a primeira transação registrada, `Amount` corresponde ao valor da operação e `Class` identifica a classe: `0` para transação normal e `1` para fraude.

## Como executar

A forma mais simples é abrir o arquivo `.ipynb` no Google Colab e selecionar **Ambiente de execução → Executar tudo**.

Para executar localmente, instale as dependências:

```bash
pip install -r requirements.txt
```

Em seguida, abra o notebook em Jupyter:

```bash
jupyter notebook deteccao_fraude_cartao_credito.ipynb
```

A execução exige acesso à internet para carregar o arquivo CSV. As bibliotecas necessárias estão relacionadas no arquivo `requirements.txt`.

## Etapas da análise

1. **Exploração:** inspeção das dimensões, dos tipos de dados, dos valores ausentes, das duplicatas e da distribuição da variável-alvo.
2. **Preparação:** transformação logarítmica da variável `Amount`, remoção de duplicatas exatas e divisão estratificada dos dados em treino, validação e teste.
3. **Treinamento:** construção e comparação de modelos de Regressão Logística, Random Forest e XGBoost, considerando o desbalanceamento entre as classes.
4. **Avaliação:** comparação dos modelos por precisão, recall, F1-score, ROC-AUC e PR-AUC.
5. **Ajuste:** otimização de hiperparâmetros com `GridSearchCV` e análise de diferentes limiares utilizando o conjunto de validação.
6. **Experimentos adicionais:** comparação de estratégias de ponderação de classes, undersampling e oversampling com SMOTE.
7. **Explicabilidade:** análise da importância das variáveis e utilização de SHAP para examinar o comportamento geral do modelo e previsões individuais.

## Cuidados metodológicos

Os dados são divididos em três conjuntos estratificados. O conjunto de treino é utilizado para ajustar os modelos e realizar a busca de hiperparâmetros. O conjunto de validação auxilia na comparação dos modelos e na escolha do limiar de decisão. O conjunto de teste permanece reservado para a avaliação final.

O `StandardScaler` é ajustado com os dados de treino. Nos experimentos com reamostragem, o procedimento é realizado dentro de um pipeline, evitando que a validação ou o teste participem dessa etapa de treinamento.

As duplicatas exatas são removidas antes da divisão dos dados, reduzindo o risco de registros idênticos aparecerem em partições diferentes.

A escolha do limiar considera o compromisso entre precisão e recall. Um limiar menor pode aumentar a quantidade de fraudes identificadas, mas também elevar o número de falsos positivos. Por isso, a decisão precisa considerar o custo de deixar uma fraude passar e o custo de investigar uma transação legítima.

## Resultados da avaliação final

O modelo selecionado para a avaliação final foi o **XGBoost**. No conjunto de teste, utilizando o limiar de decisão 0,90, foram obtidos os seguintes resultados:

| Métrica | Resultado |
|---|---:|
| Precisão | 87,10% |
| Recall | 82,65% |
| F1-score | 84,82% |
| ROC-AUC | 98,19% |
| PR-AUC | 87,19% |

Para comparação, com o limiar padrão de 0,50, o modelo apresentou precisão de 74,56%, recall de 86,73% e F1-score de 80,19%.

O limiar de 0,90 proporcionou maior precisão e melhor F1-score. Já o limiar de 0,50 apresentou recall superior, identificando uma proporção maior das fraudes, mas também produzindo mais falsos positivos.

Os valores de ROC-AUC e PR-AUC permaneceram iguais nas duas estratégias porque são calculados a partir das probabilidades produzidas pelo modelo, e não apenas das classificações obtidas com um limiar específico.

Os resultados apresentados correspondem à execução realizada no Google Colab e podem variar em outras execuções ou ambientes.

## Como interpretar as métricas

- **Precisão:** proporção dos alertas classificados como fraude que realmente correspondem a fraudes.
- **Recall:** proporção das fraudes reais que o modelo consegue identificar.
- **F1-score:** média harmônica entre precisão e recall, utilizada para avaliar o equilíbrio entre as duas métricas.
- **ROC-AUC:** avalia a capacidade do modelo de distinguir as classes em diferentes limiares.
- **PR-AUC (Average Precision):** resume a relação entre precisão e recall, sendo especialmente relevante em problemas com classes muito desbalanceadas.

Nenhuma métrica deve ser interpretada isoladamente. Um recall elevado pode vir acompanhado de muitos falsos positivos, enquanto uma precisão elevada pode significar que parte das fraudes deixou de ser identificada.

## Explicabilidade com SHAP

O SHAP estima a contribuição de cada variável para as previsões do modelo. Os gráficos globais ajudam a identificar quais componentes exercem maior influência nas decisões, enquanto as explicações individuais mostram como as variáveis contribuíram para uma previsão específica.

Essas contribuições não demonstram causalidade. Além disso, como `V1` a `V28` são componentes anonimizados por PCA, não é possível atribuir diretamente a cada um deles um significado operacional simples.

## Limitações

- A divisão aleatória estratificada é adequada ao exercício, mas uma validação temporal seria mais rigorosa para estimar o desempenho em transações futuras.
- A busca de hiperparâmetros possui escopo limitado e poderia ser ampliada.
- As métricas dependem da divisão dos dados e das versões das bibliotecas utilizadas.
- A quantidade reduzida de fraudes em comparação com as transações normais torna as estimativas da classe minoritária mais sensíveis.
- As variáveis anonimizadas limitam a interpretação dos resultados em termos de negócio.

## Conclusão

O projeto demonstra que a detecção de fraudes não deve ser baseada exclusivamente na acurácia. É necessário considerar tanto a capacidade de identificar transações fraudulentas quanto a quantidade de alertas incorretos produzidos pelo modelo.

O XGBoost apresentou resultados relevantes na avaliação final, alcançando F1-score de 84,82% com o limiar de decisão 0,90. Entretanto, a utilização do limiar 0,50 demonstrou maior capacidade de identificação das fraudes, com recall de 86,73%.

Os resultados evidenciam a importância de selecionar modelos e limiares considerando as características do problema. Uma aplicação em ambiente real exigiria validação temporal, monitoramento contínuo, análise dos custos envolvidos e revisão humana dos alertas. Uma sinalização produzida pelo modelo não representa, por si só, a confirmação de uma fraude.