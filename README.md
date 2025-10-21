# Teste Avaliativo — Engenharia / Análise de Dados

**Candidata:** Maria Eduarda dos Santos Marques  
**Matrícula:** 200023985  


## Descrição do Projeto

Este projeto foi desenvolvido como parte do teste avaliativo para vaga de **bolsista em engenharia/análise de dados**.  
O objetivo é demonstrar as seguintes competências:

- Extração de dados de uma **API pública** (ObrasGov.br)  
- Tratamento, limpeza e normalização dos dados  
- Armazenamento dos dados em um **banco relacional**  
- Análise **quantitativa e qualitativa** com visualizações  
- Comunicação clara e estruturada dos resultados  


## Etapas do Trabalho

### 1. Extração de Dados
- Utilizada a **API Consulta Cadastro Integrado de Projetos de Investimentos - ObrasGov.br**
- Foram extraídos dados sobre projetos de investimento, incluindo:
  - Nome do projeto
  - Localização
  - Órgão responsável
  - Situação do projeto
  - Valor orçado
  - Datas de início e conclusão
- Os dados foram obtidos em formato **JSON**, pronto para tratamento.

### 2. Tratamento e Limpeza de Dados
- Conversão dos dados de **JSON para DataFrame** usando Python (pandas)
- Normalização dos campos:
  - Conversão de datas para formato **YYYY-MM-DD**
  - Transformação de valores monetários para **float**
  - Padronização de textos (remoção de acentos e caracteres especiais)
- Tratamento de valores faltantes:
  - Campos críticos preenchidos com **"Não informado"**
  - Valores numéricos faltantes preenchidos com **0** ou **média** quando apropriado
- Identificação e remoção de **duplicatas**

### 3. Armazenamento em Banco de Dados
- Criação de um banco **SQLite** local
- Estrutura de tabelas:
  - **projetos**: id, nome, orgao_responsavel, localizacao, valor, data_inicio, data_fim, situacao
- Inserção dos dados tratados no banco
- Validação da integridade e consistência dos dados

### 4. Análise Quantitativa
- Cálculo de estatísticas descritivas:
  - Total de projetos por órgão responsável
  - Total de projetos por situação
  - Distribuição de valores de investimento
- Identificação de tendências:
  - Projetos com maior investimento
  - Regiões com maior número de projetos

### 5. Análise Qualitativa
- Exploração de padrões e insights:
  - Comparação entre órgãos responsáveis e valores investidos
  - Avaliação do progresso dos projetos (concluídos vs. em andamento)
  - Identificação de possíveis gargalos ou atrasos
- Observações sobre a qualidade dos dados e limitações da API

### 6. Visualizações
- Gráficos gerados com **matplotlib e seaborn**:
  - **Barras:** número de projetos por órgão e por situação
  - **Histogramas:** distribuição de valores de investimento
- Visualizações claras e interpretáveis para facilitar a comunicação dos resultados


## Como Executar no Linux

### 1. Clonar o Repositório

```bash
git clone https://github.com/EduardaSMarques/teste-engenharia-dados.git
cd teste-engenharia-dados
```
### 2. Criar e Ativar o Ambiente Virtual

```bash
python3 -m venv venv
source venv/bin/activate
```
### 3. Instalar Dependências

```bash
pip install -r requirements.txt
```

### 4. Rodar o Notebook

```bash
jupyter notebook notebooks/analise_obrasgovbr.ipynb
```


## Conclusão

Este projeto demonstra a capacidade de:

- Extrair dados de APIs públicas e trabalhar com **grandes volumes de informações**
- Realizar tratamento e normalização de dados de forma estruturada
- Armazenar dados em bancos relacionais e manter **integridade e consistência**
- Realizar **análises quantitativas e qualitativas** com base em dados reais
- Comunicar resultados de forma clara e visualmente acessível  



