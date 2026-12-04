# Etapa 03.2 — Análise exploratória de dados

## Fundamentação e escopo
Tech Challenge FIAP, Fase 1, p. 4 (requisito 3), p. 5–6 (dicionário); Análise Exploratória de Dados, aulas 01–04 (especialmente Projeto prático: Construindo um EDA); Estatística Essencial, aulas 03 e 04; CRISP-DM, aula 02. Os resultados são reproduzíveis em `notebooks/02_analise_exploratoria.ipynb`.

## Panorama
2.500 pedidos; nota média 4,38; mediana 4,40. A convenção adaptada para notas fracionárias é: detratores de 0 a menos de 7, neutros de 7 a menos de 9 e promotores de 9 a 10. Assim, são 2.109 detratores (84,36%), 281 neutros (11,24%) e 110 promotores (4,40%); NPS adaptado de −79,96. O arredondamento para o inteiro mais próximo, com empates para cima, gera −72,76 (1.975 detratores, 369 neutros, 156 promotores). A predominância de detratores permanece. Não se modificam as notas originais nem se compara diretamente o indicador adaptado com benchmarks convencionais.

## Respostas às quatro perguntas do desafio

### 1. Quais fatores parecem mais críticos para a satisfação?
As maiores associações negativas de Pearson entre as variáveis operacionais e a nota individual são dias de atraso (−0,597), reclamações (−0,497), contatos com atendimento (−0,351) e tempo de resolução (−0,191). A associação linear com tempo total de entrega é próxima de zero (+0,001). Cumprir o prazo prometido parece mais relevante que simplesmente acelerar a entrega. A correlação de Spearman mantém a ordem dos quatro fatores. Essas relações não demonstram causalidade. Recompra e CSAT são descritos separadamente por risco de indisponibilidade temporal para a previsão.

### 2. O que mais gera detratores?
Atrasos e problemas recorrentes de atendimento estão associados a avaliações baixas. Três ou mais reclamações: 1.887 detratores de 2.078 pedidos (90,81%), contra 222 de 422 (52,61%) com até duas reclamações. Três ou mais contatos: 465 de 490 (94,90%), contra 1.644 de 2.010 (81,79%) com até dois contatos. Essas condições podem coexistir; não representam efeitos independentes nem causas demonstradas.

### 3. Existe algum ponto de ruptura?
Sem atraso, 143 de 277 pedidos são detratores (51,62%); com um dia, 74,0%; dois dias, 87,9%; três dias, 96,8%. Agrupando três ou mais dias, são 943 de 962 (98,02%), com nota média 2,78; abaixo de três dias, 1.166 de 1.538 (75,81%), média 5,38. A deterioração é progressiva, não uma ruptura estatística demonstrada. Três dias é uma referência exploratória para avaliar prioridade, sem esperar três dias para agir. Os níveis extremos têm poucos pedidos.

### 4. Que tipo de cliente tende a ter NPS mais alto ou mais baixo?
As médias variam de 4,21 no Centro-Oeste a 4,49 no Sul; de 4,22 entre 30–39 anos a 4,54 entre 18–29 anos; de 4,15 até 12 meses de relacionamento a 4,55 entre 13–36 meses; de 4,19 em pedidos até 200 a 4,52 acima de 600. Diferenças descritivas pequenas em relação às operacionais, sem inferência populacional. O perfil de risco está mais associado às experiências com atraso e recorrência de reclamações ou contatos; não se estimou efeito conjunto. A recompra foi de 0% entre detratores, 38,43% entre neutros e 100% entre promotores. A separação extrema exige cautela quanto à geração da base e à disponibilidade temporal; não comprova efeito causal.

## Qualidade e governança
A análise principal preserva todos os registros. Em comparação de sensibilidade, retiram-se temporariamente 633 registros com qualquer alerta da etapa 03.1. Nos 1.867 restantes, as correlações de atraso (−0,596), reclamações (−0,466) e contatos (−0,324) mantêm a ordem. Isso não confirma a validade semântica dos campos. A base não tem datas, histórico longitudinal ou plano de amostragem conhecido. Não houve teste A/B nem inferência populacional. O EDA utiliza a base inteira, inclusive observações que futuramente poderão integrar o teste; a avaliação futura não será completamente cega à exploração e deverá ser interpretada nesse contexto. Nenhum modelo foi treinado.

## Recomendações
- Logística: acompanhar atrasos desde o primeiro dia e avaliar prioridade a partir de três dias.
- Atendimento: investigar reclamações recorrentes e contatos repetidos, revisar processos de resolução.
- CRM: acompanhar a recompra como desfecho posterior, não como preditor indisponível antes da pesquisa.
- Preparação: verificar a disponibilidade temporal dos indicadores, incluindo CSAT, reclamações e resolução; excluir identificadores da modelagem.

As recomendações são hipóteses de ação baseadas em associações observadas, não estimativas de impacto ou regras de negócio validadas.

## Revisão R02 — recompra e divulgação
A regra exploratória `repeat_purchase_30d == (nps_score >= 8)` coincide com todos os 2.500 registros: 2.282 sem recompra (notas 0–7,9), 218 com recompra (8–10), zero divergências. A separação é exata apenas nesta base; pode refletir construção ou codificação dos dados, sem comprovar origem sintética ou causalidade. Não se deve projetar retenção, retorno financeiro ou utilizar recompra como entrada preditiva. O corte 8 não redefine as faixas de NPS.
Os 12 gráficos agregados são exportados pelo notebook 02 para `reports/figures/`. Níveis operacionais com menos de 10 registros são omitidos nas tabelas e figuras públicas, sem exclusão da análise principal. Boxplots não mostram pontos individuais. A decisão reduz exposição, mas não assegura anonimização.
