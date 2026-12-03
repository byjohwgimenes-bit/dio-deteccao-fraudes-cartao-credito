# Detecção de fraudes em cartões de crédito | DIO

Projeto Python para detectar fraudes em dados reais extremamente desbalanceados. Apenas cerca de 0,17% das transações são fraudulentas: prever sempre a classe normal produz mais de 99% de acurácia, mas recall zero para fraude.

[Abra o notebook no Colab](https://colab.research.google.com/github/byjohwgimenes-bit/dio-deteccao-fraudes-cartao-credito/blob/main/deteccao_fraudes.ipynb).

## Metodologia
Leitura direta do CSV remoto, exploração da distribuição, transformação log1p de Amount, divisão estratificada 60/20/20, StandardScaler dentro do Pipeline, regressão logística e Random Forest com pesos balanceados, XGBoost com scale_pos_weight. GridSearchCV por recall, limiares 0,5 e 0,3 escolhidos na validação por recall e desempate por F1 e precisão. Teste isolado, curvas ROC e Precision-Recall, importância e SHAP.

## Resultados
As métricas reais de precisão, recall, F1 e limiar serão preenchidas após execução do notebook. Nenhum resultado foi inventado. O SHAP explica contribuições ao escore do XGBoost; componentes PCA não possuem significado semântico diretamente identificável.

## Diferenciais
Validação separada para limiar, prevenção de vazamento, contagem de falsos positivos e fraudes perdidas, explicação local SHAP.

## Execução
Abra o notebook no Colab e execute todas as células. Salve a versão com saídas no GitHub. O CSV é lido da URL e não é versionado. Projeto educacional, não validado para produção.
