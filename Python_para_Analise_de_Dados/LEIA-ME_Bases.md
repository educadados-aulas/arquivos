# Bases do curso Python para Análise de Dados

Todas as bases são **fictícias**, geradas para fins didáticos. Nomes de pessoas, CPFs, e-mails e telefones não correspondem a ninguém real.

## Ferramenta e como ler os arquivos

Usamos o **Google Colab**. Coloque a pasta `Bases` no Google Drive e monte o Drive:

```python
from google.colab import drive
drive.mount('/content/drive')
import pandas as pd
BASE = '/content/drive/MyDrive/Bases/M03_Pandas/'
cupons = pd.read_csv(BASE + 'cupons.csv')
```

## Os cenários

| Cenário | Onde aparece | Formato |
|---|---|---|
| **Vale Verde Hipermercados** (rede nacional, 60 lojas) | módulos 1 a 6 e 9 | CSV e um Excel |
| **Sabor Express** (delivery de restaurantes) | módulo 3 (JSON) | JSON aninhado |
| **Nexa Tecnologia** (RH de uma empresa) | módulo 7 | banco SQLite |
| **Grão Nobre Cafeterias** | módulo 8 | 12 planilhas Excel e 12 PDFs de faturas |

## Mapa por módulo

| Módulo | Pasta | O que tem |
|---|---|---|
| 1 | `M01_Configuracao_e_Introducao` | `amostra_cupons.csv`, `itens_cupom_2025.csv`, `projeto_modelo/` |
| 2 | `M02_Fundamentos_do_Python` | `amostra_cupons.csv`, `vendas_semana_exemplo.csv` |
| 3 | `M03_Pandas` | lojas, produtos, clientes, vendedores, cupons, itens por ano, `orcamento_lojas_2025.xlsx`, `delivery_json/` |
| 4 | `M04_Limpeza_de_Dados` | clientes, SAC, cupons e produtos de fornecedor "sujos", vendas em formato largo |
| 5 | `M05_Analise_Exploratoria` | base Vale Verde completa, `kpis_loja_mes.csv` |
| 6 | `M06_Visualizacao` | KPIs, marketing, vendas por departamento |
| 7 | `M07_Python_e_Bancos_de_Dados` | `nexa_rh.db` |
| 8 | `M08_Automacoes` | `cafeterias/` e `faturas_pdf/` |
| 9 | `M09_Machine_Learning` | churn, segmentação, KPIs, marketing mensal |
| 10 | `M10_Mercado_de_Trabalho` | modelos de README e checklist de portfólio |

## Dicionário de dados

Os cupons são uma **amostra** da rede (90 mil cupons). Os arquivos de KPIs e de marketing estão na escala real da rede.

### `lojas.csv`
60 lojas da rede (formato, cidade, UF, região, área).

Colunas: `id_loja`, `nome_loja`, `formato`, `cidade`, `uf`, `regiao`, `area_m2`, `data_abertura`

### `produtos.csv`
283 produtos em 14 departamentos, com custo e preço de tabela.

Colunas: `id_produto`, `sku`, `nome_produto`, `departamento`, `categoria`, `marca`, `preco_custo`, `preco_venda`, `perecivel`, `unidade`

### `clientes.csv`
12 mil clientes do clube de vantagens.

Colunas: `id_cliente`, `nome`, `genero`, `data_nascimento`, `cidade`, `uf`, `regiao`, `data_cadastro`, `canal_cadastro`, `faixa_renda`

### `vendedores.csv`
203 vendedores das seções assistidas (eletro, eletrônicos, casa, vestuário), com comissão e meta.

Colunas: `id_vendedor`, `nome_vendedor`, `id_loja`, `secao`, `data_admissao`, `comissao_pct`, `meta_mensal`

### `cupons.csv`
90 mil cupons fiscais (cabeçalho), 2023 a 2025. `id_cliente = 0` é compra sem identificação. `id_vendedor` só existe quando há item de seção assistida.

Colunas: `id_cupom`, `data_hora`, `id_loja`, `id_cliente`, `canal`, `forma_pagamento`, `id_vendedor`

### `itens_cupom_AAAA.csv`
Itens vendidos, um arquivo por ano (2023, 2024, 2025), cerca de 306 mil linhas no total. Valor do item = `quantidade * preco_unitario - desconto`.

Colunas: `id_item`, `id_cupom`, `id_produto`, `quantidade`, `preco_unitario`, `desconto`

### `kpis_loja_mes.csv`
Indicadores por loja e mês (60 lojas x 36 meses). Escala real da rede.

Colunas: `ano_mes`, `id_loja`, `receita_total`, `qtd_cupons`, `ticket_medio`, `visitantes`, `taxa_conversao`, `investimento_marketing`, `perdas_pct`, `qtd_funcionarios`, `nps`, `promocoes_ativas`

### `marketing_mensal.csv`
Investimento por canal e receita da rede, por mês.

Colunas: `ano_mes`, `invest_tv`, `invest_digital`, `invest_folheto`, `invest_radio_outdoor`, `cupons`, `novos_clientes_clube`, `receita_total`

### `vendas_mes_loja_departamento.csv`
Vendas agregadas por mês, loja e departamento, calculadas a partir da amostra de cupons.

Colunas: `ano_mes`, `id_loja`, `uf`, `regiao`, `formato`, `departamento`, `receita`, `itens`, `cupons`

### `amostra_cupons.csv`
20 linhas para as primeiras aulas.

Colunas: `id_cupom`, `data`, `cidade`, `cliente`, `produto`, `departamento`, `quantidade`, `preco_unitario`

### `vendas_semana_exemplo.csv`
Uma semana de vendas (10 a 16/03/2025), já juntada com cidade e produto.

Colunas: `id_cupom`, `data`, `cidade`, `uf`, `departamento`, `produto`, `quantidade`, `preco_unitario`, `desconto`, `valor`, `forma_pagamento`

### `clientes_sujo.csv`
Cadastro com nulos, duplicatas, datas e telefones fora de padrão.

Colunas: `id_cliente`, `nome`, `cpf`, `email`, `telefone`, `data_nascimento`, `cidade`, `uf`, `renda_mensal`, `data_cadastro`, `status`

### `comentarios_sac.csv`
Mensagens de SAC com CPF, e-mail, telefone, CEP e número de cupom no texto (para regex).

Colunas: `id_ticket`, `data`, `canal`, `mensagem`

### `vendas_loja_wide_2025.csv`
Receita por loja com um mês por coluna (formato largo, para melt).

Colunas: `id_loja`, `nome_loja`, `uf`, `jan_2025`, `fev_2025`, `mar_2025`, `abr_2025`, `mai_2025`, `jun_2025`, `jul_2025`, `ago_2025`, `set_2025`, `out_2025`, `nov_2025`, `dez_2025`

### `produtos_fornecedor_sujo.csv`
Planilha de fornecedor com texto bagunçado, preços como texto e datas misturadas.

Colunas: `cod_fornecedor`, `descricao`, `departamento`, `preco_custo`, `embalagem`, `validade`, `ean`

### `cupons_sujos.csv`
5,1 mil cupons com valores negativos, nulos, duplicatas e textos inconsistentes.

Colunas: `id_cupom`, `data_hora`, `nome_loja`, `id_cliente`, `canal`, `forma_pagamento`, `valor_total`

### `clube_clientes_churn.csv`
8 mil clientes do clube. Alvo: `cancelou` (1 = cancelou).

Colunas: `id_cliente`, `idade`, `genero`, `uf`, `faixa_renda`, `plano_clube`, `tempo_clube_meses`, `cupons_12m`, `valor_12m`, `ticket_medio`, `dias_desde_ultima_compra`, `usa_app`, `recebe_email`, `qtd_reclamacoes`, `pontos_resgatados`, `departamento_favorito`, `canal_preferido`, `cancelou`

### `clientes_segmentacao.csv`
5 mil clientes com RFM e comportamento, para K-Means.

Colunas: `id_cliente`, `recencia_dias`, `frequencia_12m`, `valor_12m`, `itens_por_cupom`, `pct_marca_propria`, `compras_app_pct`

### `delivery_json/pedidos_AAAA_MM.json`
Pedidos do Sabor Express (jan a mar de 2025). Cada pedido tem `cliente`, `restaurante`, lista de `itens`, `entrega` e `avaliacao` (pode ser `null`).

### `orcamento_lojas_2025.xlsx`
Abas `orcamento` (meta por loja e mês), `regioes` e `metas_margem`.

### `nexa_rh.db` (SQLite)

- **ausencias** (1424 linhas): `id_ausencia`, `id_funcionario`, `tipo`, `data_inicio`, `dias`
- **avaliacoes** (1780 linhas): `id_avaliacao`, `id_funcionario`, `ano`, `nota`
- **cargos** (32 linhas): `id_cargo`, `nome_cargo`, `nivel`, `id_departamento`, `salario_min`, `salario_max`
- **departamentos** (8 linhas): `id_departamento`, `nome_departamento`
- **funcionario_treinamento** (1766 linhas): `id_funcionario`, `id_treinamento`, `data_conclusao`
- **funcionarios** (900 linhas): `id_funcionario`, `nome`, `genero`, `data_nascimento`, `data_admissao`, `data_desligamento`, `motivo_desligamento`, `id_departamento`, `id_cargo`, `salario_atual`, `modalidade`, `cidade`
- **treinamentos** (8 linhas): `id_treinamento`, `nome_treinamento`, `carga_horaria`

### `cafeterias/`
`vendas_semana_01.xlsx` a `vendas_semana_12.xlsx` (aba `Vendas`). As semanas 7 a 12 têm uma coluna a mais, `turno`. `metas_filiais.xlsx` tem as metas e as margens-alvo.

### `faturas_pdf/`
12 faturas de fornecedores, em PDF com texto selecionável (número, emissão, vencimento, itens e total).

## Fontes externas usadas em aulas
- APIs: BrasilAPI (consulta de CEP e feriados), gratuita e sem cadastro.
- Web scraping: o site de treino books.toscrape.com, feito para praticar.
- Confira se os endereços continuam no ar antes de gravar a aula.
