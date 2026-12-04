# ecommerce-nps-intelligence

Tech Challenge — Fase 1 | FIAP Pós-Tech AI Scientist — Case NPS Preditivo.

**Status:** etapa 09 aprovada; revisão técnica R02 aprovada; R03 aprovada; R04 aprovada; R05 desenvolvida, aguardando aprovação. Revisão dos slides e vídeo suspensos.

## Objetivo
Investigar fatores associados à satisfação no e-commerce e avaliar uma estratégia preditiva antes da pesquisa de NPS, conforme o enunciado.

## Base de dados
Arquivo original da FIAP: `data/raw/desafio_nps_fase_1.csv`. O CSV está incluído apenas no pacote local; não será versionado publicamente sem confirmação de autorização de distribuição. Obtenha o CSV original no material do Tech Challenge da Fase 1 disponibilizado pela FIAP (ou solicite-o ao professor). Não foi confirmado um link público de distribuição. Crie `data/raw/`, se necessário, e coloque o arquivo com o nome exato `desafio_nps_fase_1.csv`. Confira o SHA-256 com `Get-FileHash data/raw/desafio_nps_fase_1.csv -Algorithm SHA256` (PowerShell) ou `sha256sum data/raw/desafio_nps_fase_1.csv` (Linux). Resultado esperado: `cc97b3ebb94ed7251c2ae37ee813381207023e8ef1b0cd32c339844c4347b42b`.

## Ambiente
Python 3.13.5 (versão verificada no ambiente de preparação). No terminal da raiz:

```bash
python -m venv .venv
```

Ative o ambiente com `.venv\Scripts\activate` no Windows PowerShell (ou `source .venv/bin/activate` no Linux/macOS). Se o PowerShell exigir, use `.\.venv\Scripts\Activate.ps1`.

```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```

Execute `notebooks/01_conhecimento_dados.ipynb` do início ao fim. Em seguida, execute `notebooks/02_analise_exploratoria.ipynb`. Em seguida, execute `notebooks/03_preparacao_dados.ipynb`, que recria os conjuntos locais de treino e teste. Execute então `notebooks/04_modelagem.ipynb`, que ajusta os modelos exclusivamente no treino e gera os artefatos locais. Execute `notebooks/05_avaliacao_modelo.ipynb` para avaliar os modelos persistidos no teste, sem reajuste. A instalação em um ambiente virtual novo não foi testada.

## Metodologia
CRISP-DM, com EDA e modelagem orientadas pelos materiais originais da Fase 1. Consulte `docs/00_preparacao.md`.

## Entendimento do negócio
Consulte `docs/01_entendimento_negocio.md` para as respostas ao requisito 1 do desafio.

## Definição da variável-alvo
Consulte `docs/02_definicao_target.md` para o requisito 2, a definição v1.0 de `nps_score` e os riscos associados. As notas originais são preservadas; a convenção de segmentação adaptada está documentada na EDA.

## Conhecimento e qualidade dos dados
Consulte `docs/03_data_understanding.md` e `notebooks/01_conhecimento_dados.ipynb`. A base contém 2.500 registros e 19 variáveis, sem faltantes ou duplicidades integrais. Alertas de coerência foram documentados, sem alterar o CSV.

## Análise exploratória de dados
Consulte `notebooks/02_analise_exploratoria.ipynb` e `docs/03_insights_negocio.md`. As quatro perguntas obrigatórias foram investigadas. Nota média 4,38, NPS adaptado −79,96 e 84,36% de detratores pela convenção documentada. Atraso, reclamações e contatos com atendimento são os principais sinais operacionais negativos. A análise é descritiva e não causal; os dados originais permanecem intactos.

## Preparação dos dados
Consulte `docs/04_data_preparation.md` e `notebooks/03_preparacao_dados.ipynb`. Cenário proposto: após a entrega e antes da pesquisa, condicionado à disponibilidade temporal dos atributos. São 11 entradas originais, 14 após codificação da região ajustada apenas no treino; divisão 80/20 com semente 42 (2.000/500). Indicadores de atendimento sem janela conhecida, CSAT, recompra e identificadores foram excluídos. Nenhuma linha foi removida. Os derivados em `data/processed/` não são versionados. A EDA prévia usou toda a base; a avaliação foi interna e exploratória.

## Modelagem
Consulte `docs/05_modelagem.md` e `notebooks/04_modelagem.ipynb`. Regressão linear múltipla com referência da média, validação cruzada de cinco partições exclusivamente no treino. RMSE médio interno: 2,0304 contra 2,5085 da referência. Os pipelines são gerados em `models/` e ignorados pelo Git. O teste foi utilizado somente para a avaliação da etapa 06 após o ajuste final; a EDA anterior examinou a base completa.

## Avaliação do modelo
Consulte `docs/06_avaliacao_modelo.md` e `notebooks/05_avaliacao_modelo.ipynb`. No teste de 500 registros, MAE 1,5801, MSE 3,8421, RMSE 1,9601 e R² 0,3919. Redução de RMSE de 22,04% frente à referência. Cinco previsões negativas e subestimação das notas altas limitam o uso individual. Avaliação interna, sem reajuste após teste; uso apenas exploratório até validação operacional.

## Implantação conceitual
Consulte [a proposta de implantação](docs/07_implantacao_conceitual.md). O modelo apoia a ordenação de pedidos após a entrega e antes da pesquisa, com revisão humana e capacidade definida pela operação. No teste, 99 dos 100 menores valores previstos eram detratores (23,2% de cobertura dos 427 detratores). A proposta não substitui a pesquisa nem implica implantação real; depende de validação temporal, operacional e em novos dados.

## Governança
Consulte [a consolidação da governança](docs/08_governanca.md) para controles de dados, target e modelo, riscos, rastreabilidade, reprodução e uso responsável. A publicação dos dados permanece pendente de autorização. A R05 revisou as saídas atuais; versões históricas não foram removidas. O modelo é acadêmico e não está validado para produção.

## Apresentação gerencial
Consulte a [apresentação em PowerPoint](reports/apresentacao_gerencial.pptx) e o [registro da narrativa](docs/09_storytelling_gerencial.md). A apresentação atende aos seis pontos da página 7 do desafio e usa o framework ABT da Aula 04 de EDA.

## Revisão técnica — R02
Os gráficos agregados da EDA são recriados ao executar o notebook 02 e estão em [reports/figures](reports/figures/). A recompra coincide com a regra de nota ≥ 8 em todos os registros desta base; não se infere causalidade nem impacto financeiro. A inspeção inicial não exibe mais linhas individuais. Modelo oficial e avaliação permanecem inalterados.

![Detratores por atraso](reports/figures/detratores_por_atraso.png)

## Revisão técnica — R03
Consulte [os experimentos complementares](docs/R03_experimentos_complementares.md) e execute `notebooks/06_experimentos_complementares.ipynb` após os notebooks anteriores. RMSE no teste reutilizado: A (oficial) 1,9601; B (com atendimento) 1,6899; C (apenas atraso) 1,9465. A permanece oficial; B depende de confirmação temporal e C apresenta diferença pequena. Comparações exploratórias, sem nova validação independente ou substituição de artefatos.

## Revisão técnica — R04
Consulte [a avaliação comparativa](docs/R04_avaliacao_comparativa.md) e execute `notebooks/07_avaliacao_comparativa.ipynb`. A, C e a regra de atraso identificaram 99 detratores nos 100 pedidos priorizados; B identificou 100, condicionado à disponibilidade temporal. A continua oficial. Diagnósticos de resíduos, correlação e desempenho por perfil são exploratórios no teste reutilizado. Cinco gráficos agregados são exportados automaticamente.

![Comparação operacional](reports/figures/comparacao_priorizacao.png)

## Revisão técnica — R05
[Revisão de governança](docs/R05_revisao_governanca.md): conferência das saídas dos sete notebooks, proteção dos dados e modelos locais, diagnóstico agregado da avaliação oficial e consolidação de riscos. O cenário A permanece oficial. A autorização de distribuição, a revisão do histórico remoto completo e a execução em ambiente limpo permanecem pendentes.
