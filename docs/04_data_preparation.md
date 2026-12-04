# Etapa 04 — Preparação dos dados

**Projeto:** ecommerce-nps-intelligence | **Metodologia:** CRISP-DM — Data Preparation

## 1. Fundamentação e estratégia

O requisito 4 do Tech Challenge (p. 4) solicita seleção e preparação das entradas e lógica de separação dos dados. A Aula 01 de CRISP-DM (pp. 11–12) orienta seleção, transformações, codificação categórica e separação dos conjuntos; a Aula 02 (pp. 9–10) exige respeito à disponibilidade temporal. A Aula 02 de EDA (pp. 15–17) orienta tratamento justificado de inconsistências. A Aula 03 de Estatística Essencial (pp. 9–14, 15–18) fundamenta a regressão múltipla e a interpretação de associações. A regressão é a estratégia prioritária por preservar a nota contínua; a escolha e comparação com classificação serão formalizadas na etapa 05.

## 2. Momento operacional proposto

Prever a nota individual imediatamente após a confirmação da entrega e antes da pesquisa. É um cenário acadêmico assumido: não há datas de pedido, entrega, atendimento ou pesquisa. Os atributos cadastrais devem representar o momento do pedido, e os logísticos, a entrega confirmada. A validade temporal precisa ser confirmada para utilização real; não se afirma ausência absoluta de vazamento.

## 3. Seleção de variáveis (versão 1.0)

| Variável | Decisão | Justificativa |
|---|---|---|
| customer_age | Incluir | Informação cadastral presumida no pedido; avaliar limitações de uso por perfil. |
| customer_region | Incluir | Região conhecida no pedido; codificação categórica. |
| customer_tenure_months | Incluir | Relacionamento na data do pedido, sob hipótese de registro histórico. |
| order_value | Incluir | Valor registrado no pedido. |
| items_quantity | Incluir | Quantidade registrada no pedido. |
| discount_value | Incluir | Desconto registrado; alerta semântico documentado. |
| payment_installments | Incluir | Número de parcelas contratadas, não parcelas pagas. |
| freight_value | Incluir | Frete do pedido. |
| delivery_time_days | Incluir | Tempo final disponível na entrega confirmada. |
| delivery_delay_days | Incluir | Atraso final disponível na entrega; alerta semântico documentado. |
| delivery_attempts | Incluir | Tentativas até a entrega confirmada. |
| customer_id | Excluir | Identificador; apenas auditoria. |
| order_id | Excluir | Identificador; apenas auditoria. |
| customer_service_contacts | Excluir | Janela de acumulação não informada. |
| resolution_time_days | Excluir | Resolução pode ocorrer após a previsão. |
| complaints_count | Excluir | Janela de acumulação não informada. |
| repeat_purchase_30d | Excluir | Desfecho de 30 dias possivelmente futuro. |
| csat_internal_score | Excluir | Origem e momento de coleta desconhecidos; possível proxy do alvo. |
| nps_score | Alvo | Nota individual original, nunca entrada. |

As variáveis de atendimento continuam relevantes na EDA retrospectiva, mas sua correlação não justifica o uso preditivo sem prova de disponibilidade. A escolha não usa um limiar de correlação.

## 4. Qualidade e transformações

Preservam-se os 2.500 registros. Não há faltantes nem duplicidades; não se imputa ou exclui. Mantêm-se os 633 registros com alertas de coerência (35 descontos superiores ao pedido, 121 atrasos superiores ao tempo de entrega, 511 resoluções positivas sem contato; sobreposição possível). Não se corrige sem definição operacional confirmada. A nota permanece inalterada. Não há criação de atributos derivados, normalização ou padronização: a regressão linear ordinária não exige escalonamento para ajustar previsões e as unidades originais auxiliam a interpretação.

## 5. Separação e codificação

- Divisão aleatória 80/20, `random_state=42`, sem estratificação, pois o alvo é numérico. Treino: 2.000; teste: 500. Não existe coluna temporal; não se usa ID como substituto de data.
- Clientes, pedidos e índices não se sobrepõem. O teste fica reservado à avaliação final. A EDA anterior utilizou a base completa, portanto não é totalmente cego; avaliação interna exploratória, sem alegar validação externa.
- `ColumnTransformer` com passagem direta das dez variáveis numéricas e `OneHotEncoder(drop='first', handle_unknown='error', sparse_output=False)` para região. Ajuste somente no treino. Centro-Oeste é a referência; Nordeste, Norte, Sudeste e Sul geram quatro colunas binárias. Categoria nova gera erro explícito e exige revisão, não substituição silenciosa pela referência.
- São 11 entradas originais e 14 após codificação. Na próxima etapa, o preparador deverá integrar o pipeline de modelagem, ajustado apenas no treino e, se houver validação cruzada, dentro de cada partição.

## 6. Entregáveis e validação

Notebook: `notebooks/03_preparacao_dados.ipynb`. Saídas locais em `data/processed/`: `treino_original.csv` (2000 × 12), `teste_original.csv` (500 × 12), `treino_preparado.csv` (2000 × 15), `teste_preparado.csv` (500 × 15), incluindo alvo. Os conjuntos originais selecionados possibilitam reconstruir o pipeline sem usar o teste no ajuste. Os derivados são ignorados pelo Git; o notebook os recria. Nenhum modelo foi treinado.

Verificações executadas: esquema, unicidade, completude, limites da nota, separação dos conjuntos e identificadores, alinhamento do alvo, ausência de colunas proibidas, valores finitos, preservação dos valores numéricos, igualdade das colunas codificadas, leitura de retorno dos CSVs e integridade SHA-256 do original. A ausência de datas, a semântica dos alertas e a exploração prévia do teste continuam como limitações.
