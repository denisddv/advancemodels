# StreamMax | Advanced Statistical Models

Estudo de caso acadêmico — UniFECAF. Objetivo: quem cancela, quando cancela e como agir.

## Executar
1. Clone este repositório e abra a pasta.
2. `python -m pip install -r requirements.txt`
3. `jupyter notebook notebooks/StreamMax.ipynb` e execute todas as células.
4. Os gráficos, métricas e ranking demonstrativo são gravados em `outputs/`.

## Dados e metodologia
A fonte observada é [IBM Telco Customer Churn](https://github.com/IBM/telco-customer-churn-on-icp4d/blob/master/data/Telco-Customer-Churn.csv) (7.043 clientes de telecom, não da StreamMax). A projeção agregada mantém as contagens conjuntas de contrato, suporte técnico, faixa de mensalidade, tenure e churn, sem IDs ou valores exatos. Opcionalmente, salve o CSV original em `data/telco.csv`. São excluídos 11 registros com tenure zero; TotalCharges não entra no modelo.
A regressão logística e Cox usam dados observados; efeitos mistos e A/B bayesiano usam dados simulados explicitamente. A base é transversal, sem horizonte prospectivo ou histórico longitudinal. Cox usa tenure como duração e churn como evento; o diagnóstico de proporcionalidade sinaliza restrições, por isso os HR são descritivos. O ranking é ilustrativo, não identifica clientes reais.

## Resultados de referência (execução local)
- N = 7.032; churn observado = 26,58%.
- ROC-AUC = 0,855; AP = 0,655; Brier = 0,134.
- C-index de Cox = 0,818.
- A/B simulado: P(B>A) = 98,01%; ganho médio de 4,97 pontos percentuais.

Os dados de telecom não representam a taxa mensal de churn da plataforma fictícia (3,2%). Não se trata de validação causal nem de sistema pronto para produção.
