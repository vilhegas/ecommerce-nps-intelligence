# Etapa 07 — Implantação conceitual

**Projeto:** ecommerce-nps-intelligence | **Metodologia:** CRISP-DM — Implantação

## 1. Objetivo e fundamentação

Atender ao último tópico do requisito 4 do Tech Challenge (p. 4): explicar como a solução poderia ser utilizada na prática pela empresa. A Aula 01 de CRISP-DM (p. 14) orienta conectar a entrega a decisões, acompanhar desempenho e reavaliar a solução; a Aula 04 (pp. 18–19) exemplifica a priorização de clientes conforme capacidade operacional; a Aula 03 (pp. 11–13) diferencia desempenho técnico de resultado empresarial. A proposta abaixo é uma adaptação ao caso de NPS, não uma implantação realizada.

## 2. Finalidade e evidências

A regressão linear múltipla estima a nota individual `nps_score`. Sua melhor aplicação exploratória é ordenar pedidos para revisão humana, não substituir a pesquisa nem classificar automaticamente clientes. Na avaliação interna de 500 pedidos (etapa 06), MAE = 1,5801; RMSE = 1,9601; R² = 0,3919; redução do RMSE frente à referência = 22,04%. As notas altas foram subestimadas, cinco previsões ficaram abaixo de zero e nenhuma atingiu 9. A EDA anterior utilizou toda a base. Não houve validação temporal ou externa.

## 3. Fluxo operacional proposto

1. Após confirmação da entrega, identificar os pedidos cuja pesquisa ainda não foi enviada e para os quais exista tempo hábil para revisão.
2. Validar disponibilidade e qualidade das 11 entradas originais conforme `04_data_preparation.md`; usar valores conhecidos até o instante da previsão. Identificadores servem apenas para vincular o pedido, não para prever.
3. Aplicar o pipeline persistido `models/regressao_linear.joblib`, incluindo seu codificador já ajustado. Não recalibrar durante a previsão. Registrar a versão e a saída bruta.
4. Ordenar os pedidos elegíveis em ordem crescente de nota prevista. Selecionar conforme capacidade definida pela operação, sem limiar fixo ou classificação automática. Em empates, usar ordem de confirmação de entrega, se disponível, ou critério neutro documentado.
5. Encaminhar a fila para revisão humana. Se dados estiverem incompletos, inválidos, temporalmente incertos ou houver categoria não reconhecida, não gerar pontuação: encaminhar ao fluxo normal de atendimento e registrar a ocorrência. Previsões fora de 0–10 devem ser sinalizadas como estimativas não literais; nunca apresentá-las como notas reais. Não truncar as saídas para alterar os resultados acadêmicos.
6. Verificar histórico e contexto operacional permitido; encaminhar problemas confirmados à área responsável. Não inferir uma reclamação a partir da nota prevista.
7. Realizar a pesquisa de NPS normalmente, sem direcionar a resposta, excluir clientes ou retardar o envio para melhorar o indicador. Os pedidos não priorizados continuam elegíveis ao atendimento normal.
8. Registrar intervenções e avaliações reais quando disponíveis, para acompanhar utilidade e qualidade. Após uma intervenção, a nota observada pode refletir seu efeito; não confundir esse resultado com desempenho em condições sem intervenção.

## 4. Exemplo ilustrativo com resultados existentes

Dos 500 pedidos de teste, 427 eram detratores segundo a convenção adaptada (85,4%). Entre os 100 menores valores previstos, 99 eram detratores (99%), uma concentração 13,6 pontos percentuais maior; a cobertura foi 99/427 = 23,2%, deixando 328 detratores fora da seleção. A capacidade de 100 é meramente ilustrativa, não um limiar escolhido para implantação. A seleção é retrospectiva, não prova de benefício da intervenção. A nota prevista não é probabilidade de insatisfação.

## 5. Áreas responsáveis e ações possíveis

| Área | Responsabilidade e ação proposta |
|---|---|
| Logística | Confirmar problemas de atraso ou entrega e orientar resolução; acompanhar cumprimento de prazo. |
| Atendimento | Revisar a fila, confirmar o problema e oferecer suporte adequado; registrar a ação. |
| CRM/Experiência do cliente | Coordenar contatos pertinentes, evitar duplicidade de abordagens e manter a pesquisa independente. |
| Dados | Conferir esquema, disponibilidade temporal, qualidade, desempenho e versões do modelo. |
| Gestão de operações | Definir capacidade, janela de atendimento, critérios de priorização e autorizar eventual piloto. |

Reclamações e contatos identificados na EDA podem orientar a revisão humana se disponíveis no momento da ação, mas não serão adicionados às entradas do modelo aprovado. Não conceder benefícios, negar atendimento ou tomar decisões automáticas com base exclusivamente na previsão. Restringir acesso aos dados cadastrais e revisar diferenças de desempenho por região e idade antes de uso real.

## 6. Acompanhamento proposto

| Indicador | Finalidade |
|---|---|
| MAE, RMSE, R² em novos registros com nota real | Acompanhar desempenho preditivo; comparar à referência da média do treino. |
| Proporção de detratores na fila e cobertura dos detratores | Verificar concentração e alcance, usando a mesma convenção de segmentação documentada. |
| Registros rejeitados, dados faltantes, categorias desconhecidas e saídas fora da escala | Acompanhar qualidade e falhas de aplicação. |
| Distribuição de entradas, notas e erros por perfil | Identificar mudanças e diferenças de desempenho. |
| Tempo de revisão e proporção de casos atendidos antes da pesquisa | Verificar viabilidade operacional. |
| NPS real, recompra em 30 dias e cumprimento de prazo | Acompanhar resultados empresariais, sem atribuir causalidade ao modelo. |
| Taxa de resposta à pesquisa | Identificar alterações na composição dos respondentes. |

Proposta de rotina: acompanhamento operacional por lote de pedidos e revisão periódica dos resultados quando as notas reais estiverem disponíveis. Frequência, capacidade e tolerância de erro devem ser acordadas com a empresa; não existem metas corporativas fornecidas. Antes de qualquer implantação real, confirmar datas e semântica, validar com novos dados independentes, comparar também com regra simples de priorização por atraso, revisar desempenho por perfil e aprovar um piloto supervisionado. Se houver deterioração, falhas de dados ou disparidades relevantes, suspender o uso da pontuação e revisar a solução. Eventual experimento futuro para medir impacto deve manter pesquisa independente; nenhum teste experimental é executado neste desafio.

## 7. Escopo, decisões e conclusão

O uso proposto é conceitual e condicionado à validação operacional. Não foram criados API, dashboard, integração CRM, automação, novos modelos ou dados. Nenhum reajuste foi realizado. A previsão não substitui o NPS real, não comprova aumento de recompra e não deve ser usada como critério exclusivo para atendimento. O resultado acadêmico é uma proposta documentada de aplicação prática; os controles serão consolidados na etapa 08.

Referências: FIAP, IAST — Fase 1 — Tech Challenge, p. 4; Introdução ao CRISP-DM, p. 14; Como transformar uma dor de negócio em solução de dados, pp. 18–19; Metas de negócio vs. metas analíticas, pp. 11–13. Resultados internos: `06_avaliacao_modelo.md` e `05_avaliacao_modelo.ipynb`.

## Complemento R04
A comparação exploratória com a regra de ordenar por atraso identificou 99 detratores em 100 pedidos tanto para A quanto para a regra; C produziu a mesma ordenação da regra e B identificou 100, sujeito à disponibilidade temporal. Não se demonstrou ganho operacional de A sobre a regra nessa seleção. Antes de um piloto, comparar estratégias em novos dados, definir desempate operacional e capacidade; preservar revisão humana e atendimento normal. Consulte [R04](R04_avaliacao_comparativa.md).
