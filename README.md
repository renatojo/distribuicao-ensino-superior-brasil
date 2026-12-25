# Distribuição Territorial da Oferta de Ensino Superior no Brasil

## Sobre o projeto

Este projeto investiga como a oferta de ensino superior está distribuída pelo território brasileiro e em que medida essa distribuição acompanha a distribuição da população.

A análise utiliza dados do Censo da Educação Superior, disponibilizados pelo Instituto Nacional de Estudos e Pesquisas Educacionais Anísio Teixeira (INEP), e dados populacionais do Censo Demográfico 2022, disponibilizados pelo Instituto Brasileiro de Geografia e Estatística (IBGE).

O objetivo é identificar padrões de concentração territorial da oferta, diferenças entre as redes pública e privada e possíveis desigualdades na distribuição dos locais de oferta em relação à população.

## Pergunta de pesquisa

A distribuição territorial da oferta de ensino superior acompanha a distribuição da população brasileira em idade típica de ingresso na graduação?

## Objetivos

- Descrever a distribuição das instituições e dos locais de oferta de ensino superior no Brasil.
- Investigar diferenças entre as redes pública e privada.
- Comparar a distribuição da oferta com a distribuição da população de 18 a 24 anos.
- Identificar municípios com elevada população jovem e baixa oferta local.
- Analisar padrões espaciais na distribuição da oferta de ensino superior.

## Fontes de dados

| Fonte | Dados utilizados | Ano de referência |
|---|---|---|
| INEP | Censo da Educação Superior — instituições e locais de oferta | 2025 |
| IBGE | População residente por município | 2022 |
| IBGE | População residente de 18 a 24 anos por município | 2022 |
| IBGE | Malha territorial dos municípios brasileiros | 2025 |

Os dados do INEP e do IBGE possuem anos de referência diferentes. Essa diferença será considerada na interpretação dos resultados.

## Como obter os dados

As bases originais não estão armazenadas neste repositório. Para reproduzir a análise, siga as instruções abaixo e salve os arquivos nos diretórios indicados.

### 1. Censo da Educação Superior — INEP

1. Acesse a página de [Microdados do Censo da Educação Superior](https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/microdados/censo-da-educacao-superior).
2. Localize a edição de **2025**.
3. Baixe o arquivo de microdados correspondente.
4. Extraia o conteúdo do arquivo compactado.
5. Na pasta extraída, localize as tabelas de instituições e de locais de oferta.
6. Copie os seguintes arquivos para `data/raw/inep_censo_2025/`:
   - `ces2025_microdados_tabela_ies.csv`
   - `ces2025_microdados_tabela_local_oferta.csv`

**Observação:** mantenha os nomes dos arquivos conforme indicados acima, pois os notebooks utilizam esses caminhos para carregar os dados.

### 2. População municipal — IBGE

Os dados populacionais foram obtidos por meio da [Tabela 9514 do SIDRA/IBGE](https://sidra.ibge.gov.br/tabela/9514), referente ao Censo Demográfico 2022.

Para reproduzir a extração:

1. Acesse a tabela 9514.
2. Selecione a variável **População residente**.
3. Selecione o ano **2022**.
4. Desmarque a opção **Brasil** e selecione o nível territorial **Município**.
5. Selecione o total de sexo e o total da forma de declaração da idade.
6. Para a população total, selecione todas as idades.
7. Para a população jovem, selecione as idades de **18 a 24 anos**.
8. Gere a tabela e faça o download em CSV.
9. Salve os arquivos nos seguintes caminhos:

   - `data/raw/IBGE/populacao_total.csv`
   - `data/raw/IBGE/populacao_18_24.csv`

**Importante:** ao exportar, mantenha os códigos dos municípios no arquivo. Eles serão utilizados para combinar os dados populacionais com os dados do INEP.

### 3. Malha territorial dos municípios — IBGE

1. Acesse a página de malhas territoriais do IBGE.
2. Selecione a malha municipal referente a 2025.
3. Baixe o arquivo compactado correspondente aos municípios brasileiros.
4. Salve o arquivo em `data/raw/BR_Municipios_2025.zip`.

## Estrutura do projeto

```text
distribuicao-ensino-superior-brasil/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
│   ├── 01_exploracao.ipynb
│   ├── 02_tratamento.ipynb
│   ├── 03_analise.ipynb
│   └── 04_clusterizacao.ipynb
├── outputs/
├── README.md
├── requirements.txt
└── .gitignore
```

## Tecnologias utilizadas

- Python
- Pandas
- Altair
- NumPy
- Matplotlib
- Seaborn
- GeoPandas
- Scikit-learn
- Jupyter Notebook

## Como executar

1. Clone este repositório.
2. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
3. Baixe e organize os dados conforme as instruções anteriores.
4. Execute os notebooks na ordem indicada.

## Limitações

- Os dados populacionais são referentes a 2022, enquanto os dados da educação superior são referentes a 2025.
- A localização de uma instituição ou local de oferta não representa necessariamente o município de residência dos estudantes.
- A presença de um local de oferta não significa, por si só, que todas as pessoas residentes no município tenham acesso efetivo ao ensino superior.
- Polos de educação a distância e unidades acadêmicas devem ser considerados separadamente quando a interpretação exigir essa distinção.

## Autor

Renato José Duarte Monteiro

Projeto desenvolvido como estudo independente de análise de dados.
