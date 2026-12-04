# R05 — Revisão de governança

## Escopo e referências

Revisão da R04 sem novos modelos ou experimentos. Referências: FIAP, CRISP-DM, Aula 02, pp. 9–13 (proxy, viés, vazamento e definição versionada); Ambientes de Trabalho, Aula 03, pp. 6–8 (estrutura e documentação), Aula 04, pp. 7–9 (Git); Tech Challenge, pp. 6–7 (reprodução e limitações). A governança é proporcional à entrega acadêmica.

## Saídas e proteção

Foram inspecionados os códigos e saídas armazenadas dos sete notebooks. 01 e 02 já incorporavam as medidas R02; 03 apresenta estrutura e contagens, gravando derivados locais; 04 apresenta métricas e coeficientes; 06 e 07 apresentam resultados agregados. O notebook 05 continha duas dispersões com pontos individuais e um gráfico quantil-quantil. Foram substituídos por médias por faixa real, resíduos médios e desvios padrão por quartil da previsão, e histograma agregado. O gráfico quantil-quantil foi retirado; os diagnósticos agregados não demonstram os pressupostos clássicos. Os grupos dos novos gráficos de médias têm pelo menos dez registros; esse critério preventivo não garante anonimização. Histogramas, extremos agregados e boxplots ainda podem revelar informação de distribuição; não se afirma anonimização formal.

O `.gitignore` protege CSV, Joblib, PDFs exclusivos, ZIPs e arquivos `.env` e variantes, além dos diretórios de dados. Não elimina arquivos previamente rastreados ou saídas embutidas. A árvore remota consultada nesta revisão contém arquivos até R03 (commit `5d50cb6c3fe1f48c807b40eefb3bbac96fe0a698`), sem CSV, Joblib ou PDF entre os caminhos atuais. O notebook 05 anterior contém pontos individuais; versões anteriores do notebook 01 também exibiam linhas sem IDs. Não se realizou reescrita do histórico nem verificação exaustiva de todos os objetos remotos. Eventual tratamento do histórico exige avaliar a necessidade e obter aprovação, sem push forçado nesta etapa.

## Disponibilidade do CSV

O enunciado exige reprodução da análise, mas não explicita autorização de redistribuição. Solicitar confirmação à FIAP/professor antes de publicar. Enquanto isso, obter o arquivo original no material do Tech Challenge Fase 1 ou solicitá-lo ao professor, colocar em `data/raw/desafio_nps_fase_1.csv` e conferir SHA-256 `cc97b3ebb94ed7251c2ae37ee813381207023e8ef1b0cd32c339844c4347b42b`. Não há link público verificado. A reprodução por terceiros sem acesso à base permanece condicionada à autorização ou ao acesso institucional. O pacote completo é de uso local e contém o CSV; não publicar o ZIP.

## Decisões e riscos consolidados

| Tema | Decisão preservada | Pendência |
|---|---|---|
| Alvo | Nota individual `nps_score`, v1.0, sem arredondamento; segmentação adaptada somente analítica | Confirmar método de coleta |
| Qualidade | 633 alertas preservados; sem correções arbitrárias | Confirmar semântica e atualidade |
| Recompra | Regra observada nota ≥ 8; excluída do modelo; sem inferência causal | Confirmar origem da relação |
| Modelo A | Regressão múltipla oficial, 11 entradas; sem reajuste após teste | Validação independente |
| B | Experimental, inclui atendimento; possível vazamento temporal | Confirmar janela de coleta antes de qualquer uso |
| C | Experimental, regressão simples por atraso | Validar em dados novos |
| Teste | Divisão original, EDA anterior em toda a base e reutilização em R03/R04 | Não interpretar como nova validação independente |
| Priorização | A, C e regra de atraso: 99/100; B: 100/100; comparação ilustrativa | Confirmar capacidade e utilidade em piloto; não substituir pesquisa |
| Perfil | Diagnósticos descritivos por idade e região na R04 | Não comprovam equidade ou discriminação |
| Multicolinearidade | Correlação e posto da matriz; não excluem dependência aproximada | Não há necessidade de expandir o escopo acadêmico |
| Divulgação | Saídas atuais revisadas, arquivos locais protegidos | Autorização e avaliação do histórico público |
| Reprodução | Sete notebooks em ordem, dependências fixadas | Ambiente virtual novo na R07 |

## Validação R05

Notebook 05 reexecutado com os modelos e o teste originais copiados localmente da etapa 08, cujas assinaturas correspondem às registradas. Nenhum ajuste de modelo foi executado. Métricas, contagens e arquivos de entrada preservados. Os demais notebooks foram inspecionados, não reexecutados. Os gráficos da R02/R04 e a apresentação foram preservados. As mudanças são documentais, de visualização e proteção. A revisão dos slides e vídeo segue suspensa.
