# Etapa 06 — Avaliação do modelo

## Objetivo e fundamentação
Atender ao requisito 4 do Tech Challenge (p. 4), quanto à avaliação dos resultados. Referências originais: Estatística Essencial, Aula 03, pp. 8–14 (mínimos quadrados, hipóteses e métricas); Introdução ao CRISP-DM, p. 13 (avaliação técnica e de negócio); Metas de Negócio vs. Metas Analíticas, pp. 11–13. O notebook `05_avaliacao_modelo.ipynb` reproduz a avaliação em Python.

## Protocolo
Carregar os pipelines persistidos na etapa 05 e prever os 500 registros do `teste_original.csv`. Não ajustar novamente o codificador ou o modelo, nem escolher hiperparâmetros após observar o teste. Manter as saídas brutas, sem truncamento. O conjunto foi reservado na etapa 04, porém a EDA anterior utilizou a base completa; portanto, a avaliação é interna e exploratória, não uma validação externa ou totalmente independente.

## Resultados

| Métrica | Referência (média) | Regressão múltipla |
|---|---:|---:|
| MAE | 2,0688 | 1,5801 |
| MSE | 6,3213 | 3,8421 |
| RMSE | 2,5142 | 1,9601 |
| R² | -0,0004 | 0,3919 |

O RMSE diminuiu 22,04% frente à referência. O MAE representa um desvio absoluto médio de 1,58 ponto. O RMSE de teste é próximo ao observado na validação cruzada do treino (2,0304), sem evidência de degradação expressiva nessa comparação; isso não comprova generalização futura. O R² de 0,3919 indica redução de aproximadamente 39,19% do erro quadrático em relação à média observada no teste. A referência foi ajustada no treino, não na média do teste, por isso seu R² pode ser ligeiramente negativo.

## Resíduos e amplitude
Resíduo = real menos previsto. Média -0,0273; desvio padrão amostral 1,9619. Erro absoluto até 1 ponto: 194/500 (38,8%); até 2: 343/500 (68,6%); superior a 3: 65/500 (13%). Cinco previsões negativas (1%); amplitude -1,4257 a 7,1306. Nenhuma previsão acima de 10. Na versão original, foram usados gráficos de dispersão, histograma e quantil-quantil. Na R05, a versão pública passou a exibir médias por faixa da nota real, resíduos médios com desvio padrão por quartil da previsão e histograma agregado; os pares individuais e os resíduos ordenados foram retirados. Os desvios padrão dos resíduos por quartil de previsão são 1,7755; 2,0378; 2,0697; 1,9357. A dispersão varia moderadamente, mas não permite concluir homocedasticidade. A análise quantil-quantil original era exploratória e não demonstrou normalidade; sua visualização individual foi retirada na R05. A linearidade é uma aproximação e a ausência de datas impede verificar dependência temporal. Os pressupostos necessários para inferência clássica não foram comprovados; não se atribui causalidade aos coeficientes.

| Faixa real adaptada | n | Nota real média | Nota prevista média | Resíduo médio | MAE |
|---|---:|---:|---:|---:|---:|
| Detratores | 427 | 3,6560 | 4,1364 | -0,4804 | 1,4019 |
| Neutros | 53 | 7,8038 | 5,5898 | 2,2140 | 2,2140 |
| Promotores | 20 | 9,7100 | 6,0035 | 3,7065 | 3,7065 |

O modelo superestima detratores em média e subestima notas altas; nenhuma previsão atingiu 9. A média residual próxima de zero esconde essas diferenças. Os grupos são definidos pela nota real, não por um classificador. Os promotores são poucos, portanto seus resultados são descritivos.

## Utilidade operacional
Entre os 100 pedidos com menores previsões, 99 são detratores reais (99%), ante 427/500 (85,4%) na base de teste. Isso representa 99/427 (23,2%) dos detratores, e não uma cobertura ampla. A seleção de 100 é meramente ilustrativa (20% do teste), não um limiar otimizado nem capacidade operacional confirmada. O modelo pode apoiar a priorização de revisão humana após a entrega e antes da pesquisa. Não deve substituir a pesquisa, produzir decisões automáticas ou comprovar aumento de NPS, recompra ou receita. Não há meta corporativa ou custo de intervenção fornecido.

## Governança e limitações
- Disponibilidade temporal dos atributos é hipótese operacional; não confirmada por registros datados.
- A base apresenta alertas de coerência preservados, notas fracionárias e ausência de datas; não há validação externa.
- O teste não orientou reajuste. Eventuais melhorias devem ser avaliadas em novos dados independentes.
- As previsões negativas foram preservadas para avaliação transparente. Uma regra de apresentação operacional, se adotada futuramente, deve ser documentada e validada separadamente.
- Nenhuma linha, modelo ou arquivo de teste foi modificado; o notebook verifica hashes de entrada e consistência das métricas. Não há publicação dos dados ou modelos locais.

## Conclusão
A regressão supera a referência nas quatro métricas e demonstra potencial exploratório para ordenar casos prioritários. A qualidade das estimativas individuais, sobretudo de notas altas, e a ausência de validação temporal impedem recomendar implantação automática. A etapa 07 detalhará o uso conceitual.
