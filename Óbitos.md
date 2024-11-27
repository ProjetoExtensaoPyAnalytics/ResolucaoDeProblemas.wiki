## Óbitos

A página de **Óbitos** na aplicação do **Portal de Dados de Saúde de Araranguá** tem como objetivo principal fornecer uma visualização detalhada das causas de óbitos no município de Araranguá, segmentada por causas e por sexo. A funcionalidade permite:

- **Analisar a evolução de óbitos** ao longo dos anos por causa.
- **Comparar as taxas de mortalidade entre os sexos** (masculino e feminino).
- Explorar gráficos e análises de dados relacionados à distribuição e categorias dos óbitos.

### Fonte e Processamento dos Dados

Os dados utilizados para essa aba foram extraídos de um arquivo CSV contendo informações sobre óbitos no município de Araranguá, com registros de várias causas e distribuições por sexo.

O processo de extração e tratamento dos dados envolveu:
1. Leitura do arquivo CSV com o Pandas.
2. Transformação dos dados para uma estrutura mais adequada para análise (pivotação e agrupamento por ano e indicador).
3. Utilização de gráficos interativos com Plotly para visualizações.

### Destaques do Código

#### Carregamento e Transformação dos Dados

A função `carregar_dados` carrega o arquivo CSV com as informações sobre óbitos. A função `transformar_dados` realiza a transformação dos dados, convertendo as colunas de anos em uma estrutura mais apropriada para análise de séries temporais.

```python
# Função para carregar os dados
@st.cache_data
def carregar_dados():
    df4 = pd.read_csv('obitos_completo.csv')  # Dados adicionais para óbitos
    return df4

# Função para transformar os dados
def transformar_dados(df):
    df_melted = df.melt(
        id_vars=['Indicador', 'Etiqueta'],
        value_vars=[str(ano) for ano in range(2006, 2023)],
        var_name='Ano',
        value_name='Valor'
    )
    df_melted['Ano'] = df_melted['Ano'].astype(int)
    return df_melted
```

#### Visualização: Óbitos por Causa
A visualização por causa dos óbitos apresenta os dados agrupados por indicador (causa de óbito), com um gráfico de barras agrupadas mostrando a evolução ao longo dos anos:

```python
fig_causa = plotar_bagrupada(df_filtrado_causa, tipo='barra_agrupada', color_col='Indicador', title="Óbitos por Causa", show_legend=False, cores=cores_personalizadas)
st.plotly_chart(fig_causa, use_container_width=True)
```
Essa visualização permite analisar a evolução das causas de óbitos no município, oferecendo uma visão detalhada de quais doenças ou condições foram mais prevalentes ao longo dos anos.

#### Visualização: Óbitos por Sexo
A visualização por sexo mostra a evolução dos óbitos segregados entre masculino e feminino. A distribuição dos óbitos por sexo é apresentada com gráficos de barras empilhadas, permitindo comparar as taxas de mortalidade entre os sexos ao longo dos anos:

```python
# Visualização para o sexo masculino
fig_masculino = plotar_bempilhada(df_sexo_agrupado_masculino, tipo='barra_empilhada', color_col='Indicador', title=None, show_legend=False, cores=cores_personalizadas)
st.plotly_chart(fig_masculino, use_container_width=True)

# Visualização para o sexo feminino
fig_feminino = plotar_bempilhada(df_sexo_agrupado_feminino, tipo='barra_empilhada', color_col='Indicador', title=None, show_legend=False, cores=cores_personalizadas)
st.plotly_chart(fig_feminino, use_container_width=True)
```
Esses gráficos ajudam a comparar as causas de óbitos entre os sexos, oferecendo insights sobre quais condições afetam mais cada grupo ao longo do tempo.

### Fonte dos Dados
Os dados utilizados para esta análise foram extraídos de fontes públicas, incluindo dados fornecidos pelo IBGE. A fonte dos dados é indicada abaixo:

```markdown
**Fonte dos dados:**
- [IBGE](https://cidades.ibge.gov.br/brasil/sc/ararangua/pesquisa/17/15752)
```