# 03.1 — Conhecimento e qualidade dos dados

## Fundamentação
FIAP: Introdução ao CRISP-DM (pp. 10–11); Projeto prático: Construindo um EDA (pp. 8–16); Tech Challenge (pp. 5–6).

## Inventário
Fonte: `data/raw/desafio_nps_fase_1.csv`. 2.500 registros, 19 variáveis, 2.500 clientes e pedidos únicos. Unidade de análise: experiência de compra associada ao pedido. Dicionário completo e tipos observados no notebook.

SHA-256: `cc97b3ebb94ed7251c2ae37ee813381207023e8ef1b0cd32c339844c4347b42b`.

## Qualidade
| Pilar | Resultado |
|---|---|
| Completude | 0 ausentes |
| Consistência | 0 duplicidades integrais; alertas semânticos abaixo |
| Validade | NPS entre 0 e 10; recompra binária; sem valores numéricos negativos |
| Precisão | Não verificável sem acesso à origem das medições |
| Atualidade | Não verificável por ausência de datas |

| Alerta de coerência | Registros | Percentual |
|---|---:|---:|
| Desconto superior ao pedido | 35 | 1,40% |
| Atraso superior ao tempo total de entrega | 121 | 4,84% |
| Resolução positiva sem contato | 511 | 20,44% |

Ao menos um alerta: 633 registros. Os alertas podem se sobrepor. O dicionário não confirma as regras de negócio necessárias para classificá-los como erros.

## Decisões e limitações
Preservar dados originais e não excluir registros por alertas ou valores extremos. O notebook sinaliza extremos por IIQ. A escala oficial do CSAT e a origem das notas decimais não foram informadas. Ausência de datas impede verificar atualidade e sequência de eventos. Identificadores não são grandezas; recompra posterior e outros campos com disponibilidade temporal incerta serão avaliados antes da modelagem. Nenhuma transformação ou modelagem realizada.

## Reprodução
Executar `notebooks/01_conhecimento_dados.ipynb` do início ao fim após configurar as dependências e inserir o CSV original em `data/raw/`. A etapa 03.2 responderá às quatro perguntas de negócio do requisito 3.

## Revisão R02 — divulgação
A inspeção inicial do notebook 01 passou a exibir tipos de dados em vez de linhas individuais. Estatísticas e verificações agregadas foram preservadas. O CSV não foi alterado. A revisão de privacidade dos demais notebooks e do histórico Git fica para R05.
