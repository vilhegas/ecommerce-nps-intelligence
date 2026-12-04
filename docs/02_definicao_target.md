# 02 — Definição da variável-alvo (Target)

**Projeto:** ecommerce-nps-intelligence | **Versão da definição:** 1.0

**Metodologia:** CRISP-DM — Business Understanding

## 1. Fundamentação

A definição da target traduz a necessidade do negócio em um resultado mensurável. A Aula 02 de CRISP-DM orienta a identificação da unidade, ação e período e alerta para proxy inadequado, viés, vazamento de informação e qualidade do rótulo. Este documento responde ao requisito 2 do Tech Challenge (p. 3), considerando o dicionário de dados (p. 6).

## 2. Qual variável representa a satisfação do cliente?

A variável `nps_score` representa a nota individual atribuída após a experiência de compra, em escala de 0 a 10. É a variável-alvo original para a análise e a proposta preditiva. Não corresponde ao NPS agregado da empresa.

## 3. Por que ela foi escolhida?

A nota está diretamente relacionada ao objetivo de compreender e antecipar experiências negativas. Permite investigar associações com características do pedido, logística e atendimento. Sua natureza numérica permite avaliar a abordagem de regressão estudada na disciplina de Estatística Essencial (Aula 03), mantendo a escolha final do modelo para a etapa de modelagem. A nota é um proxy de satisfação: não mede integralmente a experiência nem garante recompra ou recomendação efetiva.

## 4. Em que momento da jornada essa informação é coletada?

O enunciado informa que a pesquisa é aplicada após o encerramento da jornada de compra. Pretende-se estimar a nota antes da aplicação da pesquisa, utilizando apenas informações efetivamente disponíveis no instante da previsão. O ponto candidato é após a entrega e antes da pesquisa, com dados de atendimento disponíveis até esse momento. O prazo exato e a sequência de eventos não estão documentados; o CSV não contém datas para verificá-los. Portanto, a viabilidade temporal desse cenário é uma hipótese operacional a validar, e não um fato comprovado.

| Elemento | Definição |
|---|---|
| Unidade | Experiência de compra associada ao pedido e ao cliente |
| Resultado | Nota individual `nps_score` |
| Período | Avaliação após a experiência de compra; intervalo em dias não informado |
| Momento da previsão | Antes da pesquisa; ponto operacional exato a validar |

## 5. Existe risco de utilizar essa variável de forma inadequada?

| Risco | Implicação e cuidado |
|---|---|
| Proxy incorreto | Não confundir intenção declarada de recomendar com satisfação integral, fidelidade ou comportamento real. |
| Viés | Avaliações são subjetivas e podem refletir diferenças entre perfis; não presumir representatividade da base. |
| Leakage | Não utilizar `nps_score` como entrada. A recompra em 30 dias, CSAT interno e indicadores de atendimento exigem verificação temporal; excluir da previsão quando a disponibilidade prévia não puder ser sustentada. |
| Qualidade e interpretação do rótulo | Preservar notas fracionárias originais, documentar a convenção de segmentação e não assumir a origem desses valores. |
| Mudança de definição e target drift | Alterações no critério ou na distribuição futura das notas podem comprometer a comparabilidade e a generalização. |

## 6. Conferência pontual da definição com a base original

A verificação de consistência da target no CSV fornecido identificou 2.500 registros, 2.500 pedidos e 2.500 clientes distintos, nenhuma nota ausente, mínimo 0 e máximo 10. Existem 101 valores distintos e 2.075 notas fracionárias (83% dos registros). A origem das notas fracionárias não está explicada no enunciado. Esta conferência não constitui a EDA completa.

**Decisão:** preservar `nps_score` exatamente como recebido, sem arredondamento, imputação ou conversão definitiva em classes. A análise de detratores é obrigatória na EDA; para isso, será necessário explicitar uma convenção para notas fracionárias e verificar a sensibilidade das conclusões à convenção adotada. Uma opção a avaliar é usar intervalos [0,7), [7,9) e [9,10], extensão operacional das categorias convencionais inteiras 0–6, 7–8 e 9–10. Essa extensão não é uma regra informada pela FIAP; foi aplicada na EDA (etapa 03.2), com análise de sensibilidade documentada em `docs/03_insights_negocio.md`. A variável-alvo original continua inalterada. O NPS agregado, quando calculado, será a diferença entre os percentuais de promotores e detratores segundo a convenção explicitada, não a média das notas.

## 7. Governança simplificada da target

A definição v1.0 está vinculada à base original `data/raw/desafio_nps_fase_1.csv`. Mudanças na definição, segmentação ou momento da previsão deverão ser justificadas e versionadas neste documento e refletidas nos notebooks. A seleção final de preditores e a avaliação da modelagem ocorrerão nas etapas correspondentes. Não há implantação nem monitoramento real em produção neste desafio.

## Referências didáticas

- FIAP. Tech Challenge Fase 1 — Case NPS Preditivo, pp. 2–4 e 6.
- FIAP. Fase 1, CRISP-DM, Aula 02 — Definição do problema de negócio e como definir o alvo da modelagem preditiva (Target), pp. 7–13.
- FIAP. Fase 1, CRISP-DM, Aula 03 — Metas de negócio vs. metas analíticas, pp. 6–8.
- FIAP. Fase 1, Estatística Essencial, Aula 03 — Correlação, regressão linear simples e múltipla e avaliação de performance (MSE, MAE, R²), consultada na etapa 00.
