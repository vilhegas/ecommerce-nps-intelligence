# Etapa 05 — Modelagem

## Estratégia técnica e de negócio
O requisito 4 do Tech Challenge (p. 4) permite regressão ou classificação. A regressão linear múltipla estima a nota individual `nps_score`, preserva a granularidade decimal e permite ordenar casos para eventual recuperação da experiência pós-entrega, antes da pesquisa. Classificação de satisfeitos/insatisfeitos seria alternativa útil para triagem, mas exigiria um ponto de corte e perderia informação; não foi implementada. Não se prevê diretamente o NPS agregado.

A Aula 03 de Estatística Essencial (pp. 8–14) apresenta mínimos quadrados, regressão múltipla, sklearn/statsmodels e métricas de erro. A Aula 01 de CRISP-DM (pp. 12–13) fundamenta experimentação controlada e interpretação. Usamos `LinearRegression` do sklearn, com intercepto, sem regularização ou ajuste de hiperparâmetros. A referência simples (`DummyRegressor`) prevê a média do treino. Ambos utilizam os mesmos 11 atributos e a codificação regional da etapa 04, integrada ao pipeline; 14 entradas após transformação. Os sete campos excluídos na etapa anterior permanecem excluídos.

## Protocolo
Apenas `data/processed/treino_original.csv` (2.000 linhas) é lido pelo notebook. Validação cruzada KFold de cinco partições, embaralhadas com semente 42, 1.600 para ajuste e 400 para validação em cada rodada. O codificador é ajustado separadamente em cada partição. Os dois modelos usam as mesmas divisões. RMSE é métrica principal; MAE, MSE e R² complementam. A escolha da regressão foi estabelecida antes da comparação. Não há busca de hiperparâmetros. Previsões brutas, sem truncamento; a avaliação principal seguirá esta regra. O teste (500) permanece reservado para etapa 06, embora a EDA anterior tenha utilizado toda a base.

## Resultados internos (média ± desvio padrão amostral entre partições)
| Métrica | Referência | Regressão múltipla |
|---|---:|---:|
| MAE | 2,0493 ± 0,0760 | 1,6476 ± 0,0981 |
| MSE | 6,2988 ± 0,4375 | 4,1331 ± 0,4567 |
| RMSE | 2,5085 ± 0,0875 | 2,0304 ± 0,1142 |
| R² | −0,0025 ± 0,0026 | 0,3434 ± 0,0382 |

Redução relativa do RMSE médio de aproximadamente 19,1%. Trata-se de evidência interna, não desempenho final nem impacto de negócio. Os dois pipelines foram reajustados no treino completo. A referência prevê 4,3888. O coeficiente do atraso é −1,02437 ponto por dia adicional, condicionando às outras entradas; não é causal. Intercepto 6,67579; posto da matriz centrada 14. Houve 12 previsões de treino fora da escala [0,10]; não foram ocultadas por truncamento. A avaliação dos resíduos e dos erros em teste fica para etapa 06.

## Governança e reprodução
Execute `notebooks/04_modelagem.ipynb` após a preparação. O notebook salva `models/referencia_media.joblib` e `models/regressao_linear.joblib` localmente; a recarga reproduziu as previsões no treino. Use somente artefatos confiáveis e as mesmas versões de dependências. Os modelos derivados não serão publicados sem revisão da autorização; são recriáveis pelo notebook. O SHA-256 do treino é `6e3bbebdb3fe540b2fe498311d4a325fc769834bb970b5b7f950446cd611c338`. A ausência de datas impede confirmar disponibilidade temporal, independência temporal e deriva; a EDA prévia limita independência do teste. A regressão assume estrutura linear; coeficientes não representam causalidade, e diferenças de unidades impedem comparação direta de magnitude. O uso operacional é conceitual e exige validação dos atributos e da capacidade de intervenção. Não há evidência de ganho real de satisfação.
