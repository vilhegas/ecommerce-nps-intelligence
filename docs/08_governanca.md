# Etapa 08 — Governança dos dados e do modelo

**Projeto:** ecommerce-nps-intelligence | **Versão da documentação:** 1.1 (R05) | **Escopo:** acadêmico, sem implantação real.

## 1. Fundamentação e escopo

Consolidação transversal ao CRISP-DM, não um requisito independente do desafio. Referências originais: CRISP-DM, Aula 02, pp. 9–13 (proxy, viés, vazamento, deriva e governança da target); Ambientes de Trabalho, Aula 03, pp. 5–8 (organização e documentação); Aula 04, pp. 5–10 (Git e rastreabilidade); Tech Challenge, pp. 6–7 (reprodução e limitações). Não são introduzidos novos serviços, ferramentas ou modelos.

## 2. Governança dos dados

A fonte é o CSV `data/raw/desafio_nps_fase_1.csv`, disponibilizado pela FIAP. A unidade é a experiência associada ao pedido e cliente. São 2.500 linhas e 19 colunas, sem faltantes ou duplicidades integrais. O arquivo original é preservado; derivados são recriados em `data/processed/`. Os 633 registros com pelo menos um alerta (35 descontos acima do pedido, 121 atrasos acima do tempo de entrega, 511 resoluções positivas sem contatos; contagens sobrepostas) foram mantidos por ausência de confirmação semântica. Não há validação da origem das medições nem de sua atualidade. Consulte [qualidade dos dados](03_data_understanding.md) e [preparação](04_data_preparation.md).

O Git ignora CSVs brutos e derivados e artefatos Joblib. A publicação do CSV ou dos artefatos derivados depende de autorização; o repositório público contém código e documentação. A ausência do CSV no repositório limita a reprodução por terceiros: obtenha o arquivo original pela FIAP. Antes da entrega pública, revisar também as saídas dos notebooks para evitar exposição indevida de registros individuais ou identificadores; `.gitignore` não protege conteúdo embutido nem arquivos já rastreados. Não publicar PDFs exclusivos das aulas. A autorização de publicação permanece pendente; a revisão das saídas atuais foi realizada na R05, sem apagar versões históricas.

## 3. Governança da variável-alvo

Definição v1.0: `nps_score`, nota individual de 0 a 10 após a compra, preservada sem arredondamento; não confundir com NPS agregado. Faixas adaptadas para análise: detrator abaixo de 7, neutro de 7 a menos de 9, promotor de 9 a 10. A adaptação não é regra fornecida pela FIAP e não deve ser comparada diretamente com benchmarks convencionais. A nota é proxy da experiência, não satisfação integral ou comportamento futuro. Mudança de definição exige registro, nova versão e reavaliação. Consulte [definição da target](02_definicao_target.md).

## 4. Governança do modelo e decisões metodológicas

| Controle | Decisão registrada |
|---|---|
| Momento da previsão | Após entrega confirmada e antes da pesquisa; hipótese temporal não verificada |
| Entradas | 11 originais, 14 após codificação da região; lista em 04_data_preparation.md |
| Exclusões | IDs, recompra, CSAT, contatos, reclamações, resolução; alvo separado |
| Divisão | 80/20, semente 42, 2.000 treino e 500 teste |
| Transformações | One-Hot Encoding, Centro-Oeste de referência, categoria desconhecida gera erro; ajuste no treino e em cada partição |
| Modelo de referência | DummyRegressor, média do treino |
| Modelo principal | LinearRegression, mínimos quadrados, sem regularização |
| Validação | Cinco partições no treino; avaliação reservada sem reajuste |
| Saídas | Brutas, sem truncamento ou arredondamento na avaliação |
| Persistência | Pipelines Joblib locais; carregar somente arquivos confiáveis e em ambiente compatível |
| Uso | Ordenação exploratória para revisão humana; não substituir pesquisa |

A avaliação no teste foi conferida novamente sem ajuste: MAE 1,5801; MSE 3,8421; RMSE 1,9601; R² 0,3919. Referência: MAE 2,0688, MSE 6,3213, RMSE 2,5142, R² -0,0004. Cinco previsões fora da escala; 99 detratores entre 100 pedidos priorizados, cobertura de 23,2% dos detratores. O modelo não está aprovado para produção. Consulte [modelagem](05_modelagem.md), [avaliação](06_avaliacao_modelo.md) e [implantação](07_implantacao_conceitual.md).

## 5. Registro de riscos e limitações

| Risco | Controle atual | Pendência / ação proposta |
|---|---|---|
| Vazamento temporal | Exclusão preventiva de cinco indicadores com janela incerta ou futura, além dos IDs | Confirmar data e disponibilidade de todas as entradas antes de prever |
| Independência parcial do teste | Separação antes do ajuste; EDA prévia em toda a base documentada | Validar em novos dados independentes |
| Qualidade e semântica | Alertas documentados e análise de sensibilidade | Confirmar regras com responsáveis pelos dados |
| Proxy e notas fracionárias | Alvo original preservado; segmentação explicitamente adaptada | Confirmar metodologia da pesquisa |
| Viés por perfil | Erros por faixa de satisfação, idade e região documentados (R04) | Validar em novos dados; não alegar equidade comprovada |
| Previsões fora de 0–10 e notas altas subestimadas | Saídas brutas e erros documentados | Revisão humana; não apresentar nota negativa como resposta real |
| Deriva de dados e alvo | Definição versionada | Acompanhar distribuição, erros e mudanças de processo em dados futuros |
| Impacto de negócio não demonstrado | Proposta conceitual, sem automação | Comparação exploratória com regra de atraso realizada na R04; realizar piloto supervisionado |
| Divulgação indevida | Regras de exclusão Git | Confirmar autorização; manter revisão das saídas e tratar histórico público conforme orientação da FIAP |

## 6. Rastreabilidade e reprodução

Python 3.13.5; versões diretas fixadas em `requirements.txt`. Na raiz, criar ambiente virtual, ativá-lo, instalar com `python -m pip install -r requirements.txt` e iniciar `python -m jupyterlab`. Colocar o CSV original em `data/raw/`. Executar os sete notebooks de 01 a 07, em ordem. Os notebooks 06 e 07 são análises complementares e não substituem o modelo oficial. Os notebooks 03 e 04 recriam os derivados e modelos; o 05 avalia sem reajuste. A semente fixa reproduz a divisão; diferenças de ambiente podem alterar bytes dos artefatos, portanto comparar previsões e métricas com tolerância numérica, não exigir hashes idênticos de arquivos gerados em plataformas distintas. Instalação em ambiente novo e reexecução integral dos cinco notebooks não foram realizadas nesta etapa documental.

### Registro de integridade da cópia local

SHA-256 dos arquivos de referência presentes na etapa 08 (não são arquivos destinados ao Git público):

| Arquivo | SHA-256 |
|---|---|
| `data/processed/teste_original.csv` | `a0e24bbd1b1bd56b8403d0ffbea06b7e4f099ae198d5cb88ee33e9120fb50da1` |
| `data/processed/teste_preparado.csv` | `821f2e6374690f3119a78b6e5f89952c783cce587866192f33a5415660da7743` |
| `data/processed/treino_original.csv` | `6e3bbebdb3fe540b2fe498311d4a325fc769834bb970b5b7f950446cd611c338` |
| `data/processed/treino_preparado.csv` | `c9087f699cd5494015a79c388fc75e2510c0046aa6ce61443a4df1152277480a` |
| `data/raw/desafio_nps_fase_1.csv` | `cc97b3ebb94ed7251c2ae37ee813381207023e8ef1b0cd32c339844c4347b42b` |
| `models/referencia_media.joblib` | `107b0fad0d50f90416987dc02d5d301713930825dd624f90d7f96fe0aa18914e` |
| `models/regressao_linear.joblib` | `8881277b36ab2348f152baf553371fb0204d555441517163f315338b0cd5d78a` |

Os hashes identificam esta cópia local, não certificam a origem ou a qualidade dos dados. O CSV foi comparado com o upload original. Para conferência no PowerShell: `Get-FileHash data/raw/desafio_nps_fase_1.csv -Algorithm SHA256`.

## 7. Uso responsável e manutenção

Em eventual piloto, Ciência de Dados acompanha erros, entradas e deriva; Logística e Atendimento revisam os casos priorizados; CRM e Experiência do Cliente acompanham intervenções e NPS real; Gestão define capacidade e critérios. Nenhuma dessas responsabilidades foi atribuída a uma pessoa real. A pesquisa deve permanecer independente e acessível a todos, sem manipulação ou negação de suporte. Monitorar MAE, RMSE, R², saídas fora da escala, cobertura e concentração de detratores, cumprimento de prazo, NPS real e recompra. Não há metas nem cadência corporativa confirmadas. Alterações de dados, alvo, entradas, código ou modelo exigem registro no Git, revisão e validação em dados novos antes de adoção. Não reajustar com base no teste já observado.

## 8. Validação e situação da entrega

Nesta etapa foram conferidos o CSV e os alertas, as dependências instaladas, as saídas registradas dos cinco notebooks (sem erros registrados), as métricas reproduzidas pelos pipelines persistidos e as regras de exclusão Git. Não houve treinamento nem reexecução integral dos notebooks. A validação externa, a confirmação temporal e a autorização para divulgação continuam pendentes. O documento centraliza decisões; a apresentação e o vídeo serão desenvolvidos nas etapas seguintes.

## Registro da revisão R02
A recompra coincide exatamente com a indicação de nota ≥ 8 nos 2.500 registros. Essa relação não demonstra causalidade ou origem sintética. Mantém-se a exclusão da variável da modelagem. A exibição de linhas individuais foi removida do notebook 01; o notebook 02 exporta gráficos agregados e omite pontos individuais e níveis operacionais com menos de 10 registros da divulgação. A revisão dos notebooks atuais foi concluída na R05; o histórico público permanece sujeito a revisão e eventual tratamento autorizado.

## R03 — Experimentos complementares
A definição da target e o modelo oficial permanecem inalterados. Os cenários B e C são experimentos em memória, documentados em [R03_experimentos_complementares.md](R03_experimentos_complementares.md). B utiliza indicadores de atendimento cuja disponibilidade temporal não está comprovada; o ganho aparente não autoriza implantação. O teste reutilizado não é independente. Não houve gravação de modelos complementares ou previsões individuais.

## Revisão R04
A permanece oficial. Comparação exploratória: 99/100 detratores para A, C e regra de atraso; 100/100 para B, condicionado à janela temporal. C e regra produzem a mesma ordenação com desempate estável. Não há evidência de vantagem operacional de A nessa capacidade específica. Diagnósticos por idade e região não comprovam equidade ou discriminação. Posto completo não exclui multicolinearidade aproximada. Consulte [a avaliação comparativa](R04_avaliacao_comparativa.md). Nenhum modelo persistido foi alterado.

## Revisão R05
Consulte [a revisão de governança](R05_revisao_governanca.md). A versão pública do notebook 05 utiliza apenas diagnósticos agregados. A revisão não comprova anonimização nem elimina conteúdo de commits anteriores. A autorização da FIAP permanece pendente. Nenhum modelo foi reajustado.
