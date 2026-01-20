# Projeto-Telecom-Alura

📊 Análise de Evasão de Clientes (Churn) – Telecom
📌 Descrição do Projeto

Este projeto tem como objetivo analisar a evasão de clientes (Churn) em uma empresa de telecomunicações, utilizando dados históricos de clientes. A análise busca identificar padrões e fatores associados ao cancelamento dos serviços, auxiliando na tomada de decisões estratégicas voltadas à retenção de clientes.

O projeto envolve etapas de limpeza de dados, análise exploratória e visualização, culminando em insights e recomendações práticas.

🎯 Objetivos

Entender a proporção de clientes que cancelam o serviço

Identificar características associadas ao churn

Analisar a influência de variáveis categóricas e numéricas na evasão

Gerar insights que apoiem estratégias de retenção de clientes

🗂️ Fonte dos Dados

Dados fornecidos via API/arquivo JSON

Informações sobre perfil do cliente, serviços contratados, pagamentos e faturamento

🧹 Limpeza e Tratamento dos Dados

As principais etapas realizadas foram:

Importação dos dados diretamente do Google Drive

Normalização (flatten) de estruturas JSON aninhadas

Conversão de colunas numéricas (tempo de contrato, valores de cobrança)

Padronização de variáveis categóricas (Yes/No → 1/0)

Tratamento de valores ausentes

Criação da variável Contas_Diarias, a partir do faturamento mensal

Esses passos garantiram um dataset consistente e pronto para análise.

🔍 Análise Exploratória de Dados (EDA)

Durante a EDA, foram realizadas as seguintes análises:

📊 Distribuição do Churn

Identificação da proporção de clientes que permaneceram versus os que cancelaram

Verificação de desbalanceamento entre as classes

📌 Variáveis Categóricas

Churn por gênero

Churn por tipo de contrato

Churn por método de pagamento

Insight principal: contratos mensais apresentam taxas de churn significativamente maiores.

📈 Variáveis Numéricas

Comparação do tempo de contrato entre clientes com e sem churn

Análise do total gasto e do valor mensal

Uso de boxplots e histogramas para entender as distribuições

Insight principal: clientes com menor tempo de permanência tendem a cancelar mais.

🧠 Principais Insights

O churn não ocorre de forma aleatória

Clientes nos primeiros meses de contrato são mais propensos a cancelar

Contratos mensais representam maior risco de evasão

Valores mensais elevados podem aumentar a probabilidade de churn

Forma de pagamento influencia a retenção

📌 Recomendações

Com base na análise, recomenda-se:

Implementar ações de retenção nos primeiros meses de contrato

Incentivar contratos de maior duração com benefícios

Avaliar políticas de preço para clientes com cobranças mensais elevadas

Estimular métodos de pagamento automáticos

Utilizar os insights obtidos como base para futuros modelos preditivos de churn

🛠️ Tecnologias Utilizadas

Python

Pandas

Matplotlib

Google Colab
