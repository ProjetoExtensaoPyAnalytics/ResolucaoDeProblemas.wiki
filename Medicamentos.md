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
# Entrada do nome do medicamento pelo usuário
medicamento_input = st.text_input("Digite o nome do medicamento:")

# Verificação se o medicamento está presente no dataset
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
