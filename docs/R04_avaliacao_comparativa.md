# R04 — Avaliação comparativa dos modelos

## Escopo e referências
Revisão complementar, não obrigatória: Tech Challenge pp. 4–5; Estatística Essencial Aula 03 pp. 8–14, 15–17 (resíduos, métricas e correlação); Introdução ao CRISP-DM p. 13 (avaliação técnica e de negócio); CRISP-DM Aula 02 pp. 9–10 (viés e disponibilidade temporal). Posto da matriz e análise por grupos são diagnósticos adicionais, não requisitos da FIAP.

## Protocolo
Notebook `07_avaliacao_comparativa.ipynb`: reconstrói a divisão 2.000/500 com semente 42 e cinco partições da R03, ajusta os mesmos modelos em memória e reproduz as métricas. Não grava modelos, nem modifica os notebooks oficiais. Teste reutilizado após EDA da base completa; nenhuma comparação constitui validação independente. Sem arredondamento ou truncamento das previsões.

## Métricas no teste reutilizado
| Cenário | MAE | MSE | RMSE | R² | Fora da escala |
|---|---:|---:|---:|---:|---:|
| Referência | 2,0688 | 6,3213 | 2,5142 | −0,0004 | 0 |
| A | 1,5801 | 3,8421 | 1,9601 | 0,3919 | 5 |
| B | 1,3352 | 2,8556 | 1,6899 | 0,5481 | 8 |
| C | 1,5774 | 3,7887 | 1,9465 | 0,4004 | 5 |

## Resíduos
Real menos previsto. A: média −0,0273, desvio padrão amostral 1,9619, 13% com erro absoluto > 3. B: +0,0486, 1,6909, 9%. C: −0,0423, 1,9480, 12%. B reduz a dispersão, mas tem mais previsões fora da escala. Média próxima de zero não comprova ausência de viés. Não foram realizados novos testes de hipóteses.

## Multicolinearidade
Posto da matriz de treino com intercepto: A 15/15, B 18/18, C 2/2. Maior correlação absoluta entre entradas codificadas: A 0,2662; B 0,7494; C não aplicável. Ausência de dependência linear perfeita não exclui multicolinearidade aproximada. Não houve VIF, regularização ou seleção de entradas.

## MAE por região
| Região | n | A | B | C |
|---|---:|---:|---:|---:|
| Centro-Oeste | 87 | 1,6088 | 1,2625 | 1,5909 |
| Nordeste | 102 | 1,4872 | 1,2753 | 1,4866 |
| Norte | 111 | 1,4878 | 1,3800 | 1,4951 |
| Sudeste | 102 | 1,5973 | 1,3594 | 1,5876 |
| Sul | 98 | 1,7382 | 1,3860 | 1,7426 |

## MAE por idade
| Faixa | n | A | B | C |
|---|---:|---:|---:|---:|
| Até 29 | 109 | 1,5522 | 1,4269 | 1,5850 |
| 30–44 | 156 | 1,5950 | 1,3740 | 1,6067 |
| 45–59 | 144 | 1,8146 | 1,4038 | 1,7675 |
| 60 ou mais | 91 | 1,2171 | 1,0501 | 1,2172 |

Faixas descritivas escolhidas nesta revisão; grupos com menos de dez registros omitidos, sem excluir registros dos cálculos gerais. Diferenças não comprovam discriminação ou significância. B tem menor MAE em todos os grupos; Sul tem maior MAE regional em todos os cenários.

## Comparação operacional
Detrator pela convenção adaptada: nota abaixo de 7. Seleção ilustrativa de 100 pedidos dentre 500 (427 detratores). Ordenação estável, com empates resolvidos pela ordem original do teste. Sem otimização do tamanho da seleção.

| Método | Detratores selecionados | Cobertura | Detratores não selecionados |
|---|---:|---:|---:|
| A | 99 | 23,19% | 328 |
| B | 100 | 23,42% | 327 |
| C | 99 | 23,19% | 328 |
| Regra de atraso | 99 | 23,19% | 328 |

C reproduz exatamente a ordenação por atraso com o mesmo desempate (coeficiente negativo). A não demonstra vantagem sobre a regra nessa capacidade específica; B acrescenta um detrator, mas depende de disponibilidade temporal não confirmada. A prevalência de detratores é 85,4%. Igualdade de contagem não implica seleção dos mesmos pedidos nem equivalência geral.

## Decisão
A continua oficial. B e C permanecem exploratórios; não selecionar um novo modelo pelo teste reutilizado. Recomenda-se comparar a regra simples em novos dados antes de um piloto; não se demonstrou impacto sobre NPS ou recompra. Não há necessidade de expandir a modelagem nesta entrega. Apresentação e vídeo seguem suspensos.

## Gráficos e reprodução
Execute o notebook 07 após os anteriores. Cinco PNGs agregados são gerados em `reports/figures/`: comparação dos modelos, distribuição dos resíduos, erro por região, erro por idade e comparação da priorização. Não são exportadas previsões individuais. Instalação limpa e execução integral ainda pendentes (R07).
