## Medicamentos

A página de **Medicamentos** na aplicação do **Portal de Dados de Saúde de Araranguá** tem como objetivo principal facilitar a consulta de medicamentos disponíveis na rede pública de saúde do município. Essa funcionalidade permite:  

- **Buscar medicamentos** e verificar onde estão disponíveis nas unidades públicas de saúde.  
- Explorar **gráficos e análises de dados** relacionados à distribuição e categorias dos medicamentos em Araranguá.  

### Fonte e Processamento dos Dados  

Os dados utilizados para essa aba foram extraídos do documento **REMUME** (Relação Municipal de Medicamentos Essenciais de Araranguá), disponível em formato PDF no portal de saúde pública do município ([link para o documento](http://saude.ararangua.sc.gov.br:81/site/images/arquivos/REMUME.pdf)).  

O processo de extração e tratamento dos dados envolveu:  
1. Uso de bibliotecas Python para **extração de informações de PDFs**, como `PyPDF2` e `pdfplumber`.  
2. Ajustes manuais para corrigir inconsistências nos dados e garantir maior precisão.  
3. Conversão das informações extraídas para um arquivo Excel estruturado, utilizado como fonte para as visualizações.  

### Destaques do Código  

#### Consulta de Medicamentos  

A funcionalidade de consulta de medicamentos permite buscar um medicamento pelo nome e verificar onde ele está disponível. Abaixo, o trecho responsável pela implementação:  

```python
#entrada do nome do medicamento pelo usuario
medicamento_input = st.text_input("Digite o nome do medicamento:")

#verifica se o medicamento esta presente no dataset
if medicamento_input:
    normalized_input = medicamento_input.lower()
    filtered_df = df[df['Medicamento'].str.lower().str.contains(normalized_input)]

    if not filtered_df.empty:
        st.success(f"✅ O medicamento '{medicamento_input}' está disponível.")
        local_de_acesso = filtered_df['Local de acesso'].unique()
        st.write("Disponível nos locais:")
        st.markdown(", ".join(f"`{loc}`" for loc in local_de_acesso))
    else:
        st.warning(f"⚠️ O medicamento '{medicamento_input}' não está disponível.")
```

Aqui, o usuário insere o nome do medicamento na caixa de texto, e o sistema realiza a busca no dataframe, retornando as unidades de saúde onde ele está disponível.

Visualização: Medicamentos por Apresentação
Essa visualização agrupa os medicamentos com base em suas apresentações (como comprimidos, xaropes e injeções) e exibe a quantidade disponível em cada categoria por meio de um gráfico de barras:

python
Copy code
df['Apresentação Agrupada'] = df['Apresentação'].apply(agrupar_apresentacao)
presentation_count = df['Apresentação Agrupada'].value_counts()

presentation_fig = px.bar(
    x=presentation_count.index,
    y=presentation_count.values,
    labels={'x': 'Apresentação Agrupada', 'y': 'Quantidade de Medicamentos'},
    title="Medicamentos por Apresentação Agrupada",
    color=presentation_count.index,
    color_discrete_sequence=px.colors.qualitative.Set2
)
st.plotly_chart(presentation_fig)
Este gráfico ajuda a compreender quais formas de apresentação dos medicamentos são mais comuns, auxiliando no planejamento e atendimento às necessidades dos pacientes.

Visualização: Medicamentos por Unidade de Saúde
A distribuição de medicamentos entre as unidades de saúde é apresentada em outro gráfico, como mostrado no trecho abaixo:

python
Copy code
farmacia_count = df[df['Local de acesso'].str.contains("Farmácia Bom Pastor", case=False, na=False)].shape[0]
ubs_count = df[df['Local de acesso'].str.contains("UBS", case=False, na=False)].shape[0]

bar_fig = px.bar(
    x=["Farmácia Bom Pastor", "UBS"], 
    y=[farmacia_count, ubs_count],
    labels={'x': 'Unidade de Saúde', 'y': 'Quantidade de Medicamentos'},
    title="Número de Medicamentos por Unidade de Saúde",
    color=["Farmácia Bom Pastor", "UBS"],
    color_discrete_sequence=["lightgreen", "lightblue"]
)
st.plotly_chart(bar_fig)
Esse gráfico permite identificar quais unidades possuem maior ou menor disponibilidade de medicamentos, auxiliando na distribuição e no acesso equitativo aos medicamentos.

Esperamos que essa aba contribua para a transparência e acessibilidade dos dados de saúde pública em Araranguá. Caso queira contribuir ou relatar problemas, fique à vontade para abrir uma issue!