# R03 — Experimentos complementares de modelagem

## Objetivo e fundamentação
Investigar parcimônia e o ganho aparente de informações de atendimento, sem substituir o modelo oficial. FIAP: Estatística Essencial, Aula 03, pp. 5–14 (regressões simples e múltipla, mínimos quadrados, métricas); CRISP-DM, Aula 01, pp. 12–13 (experimentação), Aula 02, pp. 9–10 (vazamento); Tech Challenge, pp. 4–5. A implementação utiliza sklearn, biblioteca indicada na aula, em vez do exemplo com statsmodels.

## Protocolo
CSV original verificado por SHA-256. Mesmos índices, ordem e semente 42 da divisão original (2.000/500); KFold com cinco partições, embaralhamento e semente 42, 1.600/400 por rodada. Mesmo alvo `nps_score`, mínimos quadrados com intercepto e codificação da região ajustada dentro de cada partição; nenhuma imputação, normalização, remoção de registros ou truncamento. O notebook 06 reconstrói a divisão diretamente do CSV para recuperar as entradas excluídas no cenário B. Compara com os derivados oficiais quando disponíveis. Os ajustes são exclusivamente no treino e em memória; nenhum modelo é salvo ou sobrescrito.

| Cenário | Entradas originais/codificadas | Definição |
|---|---:|---|
| Referência | 11/14 (ignoradas pelo estimador) | Média do treino |
| A | 11/14 | Entradas oficiais: idade, relacionamento, região, valor, itens, desconto, parcelas, tempo de entrega, atraso, frete, tentativas |
| B | 14/17 | A + customer_service_contacts, resolution_time_days, complaints_count |
| C | 1/1 | delivery_delay_days |

Todos excluem identificadores, CSAT e recompra. O cenário B utiliza os valores tal como registrados, não uma janela temporal comprovada. Não é possível confirmar se os três atributos de atendimento antecedem a pesquisa. A e C também dependem de confirmação temporal. O atraso final deve estar disponível após a entrega, antes da pesquisa. A recompra coincide com a regra de nota ≥ 8 nesta base e não é entrada.

## Validação cruzada (médias)
| Cenário | MAE | MSE | RMSE | R² | DP RMSE |
|---|---:|---:|---:|---:|---:|
| Referência | 2,0493 | 6,2988 | 2,5085 | -0,0025 | 0,0875 |
| A | 1,6476 | 4,1331 | 2,0304 | 0,3434 | 0,1142 |
| B | 1,3221 | 2,7996 | 1,6726 | 0,5539 | 0,0509 |
| C | 1,6472 | 4,1229 | 2,0279 | 0,3450 | 0,1148 |

| Partição | A | B | C |
|---|---:|---:|---:|
| 1 | 2,1368 | 1,7164 | 2,1286 |
| 2 | 1,8552 | 1,6113 | 1,8524 |
| 3 | 2,0098 | 1,6587 | 2,0069 |
| 4 | 2,0219 | 1,6435 | 2,0177 |
| 5 | 2,1286 | 1,7330 | 2,1339 |

DP amostral entre partições, não intervalo de confiança. B melhora em todas as partições, mas isso não elimina risco temporal. C melhora em quatro de cinco; diferença média pequena.

## Teste reutilizado (exploratório)
| Cenário | MAE | MSE | RMSE | R² | Fora da escala |
|---|---:|---:|---:|---:|---:|
| Referência | 2,0688 | 6,3213 | 2,5142 | -0,0004 | 0 |
| A | 1,5801 | 3,8421 | 1,9601 | 0,3919 | 5 |
| B | 1,3352 | 2,8556 | 1,6899 | 0,5481 | 8 |
| C | 1,5774 | 3,7887 | 1,9465 | 0,4004 | 5 |

B reduz o RMSE em 13,79% frente a A, sob hipótese temporal não confirmada. C reduz aproximadamente 0,70%; coeficiente de atraso -1,02438 ponto por dia, associação não causal. A diferença pequena não demonstra superioridade. Não usar o teste reutilizado para escolha definitiva: a EDA examinou a base completa e os experimentos foram propostos após conhecer o teste. A permanece oficial. B não está aprovado para produção. C merece comparação operacional na R04. Novos dados independentes e confirmação temporal são necessários para qualquer mudança de modelo.

## Reproduzir e validar
Executar `notebooks/06_experimentos_complementares.ipynb` com o CSV original e o ambiente declarado. Preferencialmente depois dos notebooks 01–05 para também conferir os derivados. O notebook verifica dimensões, separação de identificadores, cobertura das partições, exclusão de entradas proibidas, dimensões dos coeficientes, finitude das previsões, reprodução do RMSE oficial e integridade do CSV. Não grava previsões individuais ou novos modelos. A revisão de resíduos, perfis, multicolinearidade e referência operacional fica na R04; ambiente novo na R07.
