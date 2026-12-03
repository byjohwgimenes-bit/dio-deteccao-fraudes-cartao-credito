# Detecção de fraudes em cartões de crédito | DIO

Projeto Python para detectar fraudes em dados reais extremamente desbalanceados. Apenas cerca de 0,17% das transações são fraudulentas: prever sempre a classe normal produz mais de 99% de acurácia, mas recall zero para fraude.

[Abra o notebook no Colab](https://colab.research.google.com/github/byjohwgimenes-bit/dio-deteccao-fraudes-cartao-credito/blob/main/deteccao_fraudes.ipynb).

## Metodologia
Leitura direta do CSV remoto, exploração da distribuição, transformação log1p de Amount, divisão estratificada 60/20/20, StandardScaler dentro do Pipeline, regressão logística e Random Forest com pesos balanceados, XGBoost com scale_pos_weight. GridSearchCV por recall, limiares 0,5 e 0,3 escolhidos na validação por recall e desempate por F1 e precisão. Teste isolado, curvas ROC e Precision-Recall, importância e SHAP.

## Resultados reais — conjunto de teste

284.807 transações, 492 fraudes (0,1727%), sem valores nulos. O baseline que prevê sempre normal tem 99,8273% de acurácia e recall zero. O teste contém 98 fraudes.

| Modelo | Limiar | Precisão | Recall | F1 | AP | ROC-AUC | Falsos positivos | Fraudes perdidas |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Regressão logística | 0,3 | 3,04% | 91,84% | 5,88% | 0,7168 | 0,9724 | 2875 | 8 |
| XGBoost | 0,3 | 7,21% | 90,82% | 13,35% | 0,7418 | 0,9733 | 1146 | 9 |
| Random Forest | 0,3 | 48,60% | 88,78% | 62,82% | 0,7934 | 0,9779 | 92 | 11 |

A regressão logística encontrou 90 de 98 fraudes, mas gerou muitos alertas incorretos. Random Forest apresentou o melhor F1 e AP, sendo uma alternativa mais equilibrada para investigação humana. A escolha depende do custo de fraudes perdidas e falsos positivos.

Na validação, reduzir o limiar de 0,5 para 0,3 aumentou o recall dos três modelos, com redução da precisão. Os melhores hiperparâmetros por recall foram C=0,1 para logística, profundidade 8 para Random Forest e profundidade 3 para XGBoost.

## Explicabilidade SHAP

O notebook executado contém gráficos de importância, beeswarm e waterfall do XGBoost. A explicação local corresponde a uma transação normal marcada como fraude, com escore de 0,664853 acima do limiar 0,3: um falso positivo. O waterfall permite examinar as contribuições individuais ao escore bruto do modelo. Os componentes PCA não possuem significado semântico diretamente identificável; SHAP não estabelece causalidade. As saídas gráficas estão preservadas no notebook.

## Diferenciais
Validação separada para limiar, prevenção de vazamento, contagem de falsos positivos e fraudes perdidas, explicação local SHAP.

## Execução
O notebook já contém as saídas da execução no Colab. Para reproduzir, abra-o e execute todas as células. O CSV é lido da URL e não é versionado. Projeto educacional, não validado para produção.
