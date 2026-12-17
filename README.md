# vehicles_env
# Análise de anúncios de veículos

Aplicativo web feito com Streamlit para explorar um conjunto de dados de anúncios de veículos usados.

## O que o aplicativo faz

- Exibe um cabeçalho e carrega os dados a partir de `vehicles_us.csv`.
- Permite gerar um **histograma** (distribuição da quilometragem) com um clique.
- Permite gerar um **gráfico de dispersão** (quilometragem x preço) com um clique.
- Os gráficos são interativos (Plotly Express): zoom, passar o mouse para ver valores e filtrar.

## Como executar localmente

1. Crie e ative um ambiente virtual.
2. Instale as dependências: `pip install -r requirements.txt`
3. Inicie o aplicativo: `streamlit run app.py`

## Tecnologias

Python, pandas, Plotly Express e Streamlit.

## Deploy

O aplicativo está publicado no Render: <[cole aqui o link](https://vehicles-env-z2j9.onrender.com)>