# Etapa 01 — Entendimento do negócio

Tech Challenge — Fase 1 | FIAP Pós-Tech AI Scientist | Case NPS Preditivo

## 1. Qual problema de negócio está sendo resolvido?

O crescimento do e-commerce ampliou o volume de pedidos, entregas e interações com clientes, trazendo desafios para a experiência de compra. O enunciado relata variação na satisfação mesmo entre consumidores sujeitos a condições operacionais aparentemente semelhantes. A coleta do NPS somente após a jornada limita a identificação antecipada de experiências negativas.

A dor de negócio é a dificuldade de compreender os fatores associados à satisfação e antecipar experiências negativas antes da pesquisa. A proposta é investigar dados de pedidos, logística e atendimento e avaliar uma estratégia preditiva que permita priorizar ações preventivas. Não se pressupõe que os fatores operacionais causem insatisfação: suas associações serão investigadas na EDA.

## 2. Por que o NPS é importante para um e-commerce?

O Net Promoter Score (NPS) mede a disposição declarada dos consumidores de recomendar uma empresa, produto ou serviço. Na convenção usual, respostas inteiras de 0 a 6 são detratoras, 7 a 8 neutras e 9 a 10 promotoras. O indicador agregado é o percentual de promotores menos o percentual de detratores e varia de -100 a +100. A regra operacional para os dados fornecidos será discutida na etapa 02.

No e-commerce, o NPS sintetiza uma percepção da jornada, que envolve pedido, pagamento, entrega e atendimento. Acompanhar esse indicador pode revelar segmentos que merecem investigação, orientar melhorias operacionais e apoiar ações de relacionamento. Não substitui indicadores operacionais nem demonstra, por si só, comportamento futuro.

## 3. Quais áreas poderiam se beneficiar desses insights?

| Área | Aplicação potencial |
|---|---|
| Logística | Investigar atrasos, prazos e tentativas de entrega para priorizar melhorias. |
| Atendimento | Examinar contatos, reclamações e tempo de resolução para identificar oportunidades de melhoria. |
| Pricing | Avaliar associações de valor do pedido, descontos e frete com satisfação. |
| Produto | Identificar oportunidades de melhoria da jornada de compra; detalhes de produto exigiriam dados adicionais. |
| Marketing e CRM | Orientar ações de relacionamento e fidelização. |
| Estratégia | Priorizar iniciativas de experiência do cliente com base nas evidências. |

## 4. Como o NPS impacta recompra, boca a boca e market share?

- **Recompra:** uma experiência positiva pode favorecer confiança e intenção de comprar novamente. Uma experiência negativa pode reduzir essa disposição. O campo `repeat_purchase_30d`, previsto no dicionário, permite investigar a associação entre avaliação e recompra em 30 dias; não comprova causalidade.
- **Boca a boca:** promotores podem recomendar a marca e detratores podem compartilhar experiências negativas. Isso pode influenciar a reputação e a aquisição de novos clientes. A intenção de recomendar não equivale a recomendações efetivamente realizadas, que não estão identificadas no dicionário.
- **Market share:** fidelização e recomendações podem contribuir indiretamente para a competitividade, aquisição e retenção de clientes, favorecendo a participação de mercado. Entretanto, participação de mercado depende também de preço, concorrência e outros fatores. A base não informa vendas totais do mercado ou de concorrentes; não é possível medir esse efeito com os dados disponíveis.

## 5. Quais indicadores de mercado poderiam complementar a análise?

| Indicador | Finalidade |
|---|---|
| Benchmark de NPS do e-commerce | Contextualizar a satisfação em relação a empresas comparáveis, considerando metodologia e período. |
| SLA logístico e taxa de entregas no prazo | Comparar qualidade e previsibilidade das entregas com padrões operacionais ou setoriais. |
| Indicadores de concorrência | Comparar preços, frete, prazos e condições de atendimento. |
| Participação de mercado | Contextualizar a posição competitiva da empresa, quando houver dados comparáveis de vendas do setor. |

Esses indicadores são sugestões conceituais, não dados coletados nem benchmarks medidos neste projeto.

## 6. Pergunta orientadora e objetivos

**Pergunta central:** quais fatores de pedidos, logística e atendimento estão associados à satisfação dos clientes e como esses dados podem apoiar a identificação de experiências negativas antes da aplicação da pesquisa de NPS?

**Objetivo de negócio:** melhorar a experiência do cliente por meio da identificação de oportunidades de intervenção preventiva. Indicadores de acompanhamento possíveis: NPS agregado, proporção de detratores, recompra em 30 dias e cumprimento dos prazos de entrega.

**Objetivo analítico:** identificar padrões e segmentos associados à satisfação e avaliar a capacidade de estimar a avaliação individual antes da pesquisa, usando informações disponíveis no momento da previsão. As métricas técnicas serão definidas na etapa de modelagem.

O sucesso acadêmico desta etapa consiste em formular um problema claro, investigável e alinhado à tomada de decisão. Não foram estipuladas metas quantitativas de melhoria de NPS ou recompra, pois o enunciado não apresenta metas corporativas nem informações suficientes para estimar o efeito de uma intervenção.

## Referências didáticas

- FIAP. IAST - Fase 1 - Tech Challenge.pdf, pp. 2–3 e dicionário de dados, pp. 5–6.
- FIAP. Aula 01 — Introdução ao CRISP-DM, pp. 9–10.
- FIAP. Aula 02 — Definição do problema de negócio e como definir o alvo da modelagem preditiva, pp. 5–9.
- FIAP. Aula 03 — Metas de negócio vs. metas analíticas, pp. 5–13.
- FIAP. Aula 04 — Como transformar uma dor de negócio em solução de dados, pp. 5–10.

Os materiais fundamentam a metodologia. A definição convencional de NPS é contexto conceitual complementar; as aplicações e os impactos descritos são possibilidades de negócio, não resultados observados. Não foi realizada pesquisa externa, EDA ou modelagem nesta etapa.
