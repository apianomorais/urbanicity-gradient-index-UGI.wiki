# Guia de Instalação

Esta página fornece instruções para instalar as dependências necessárias para o aplicativo Shiny (R) e o script Python.

## Aplicativo R / Shiny

### Requisitos
- R (>= 4.0)
- RStudio (recomendado, mas opcional)

### Instalar pacotes
Abra o R ou RStudio e execute:

install.packages(c(
  "shiny",
  "shinydashboard",
  "DT",
  "plotly",
  "shinycssloaders",
  "shinyWidgets",
  "readr",
  "dplyr",
  "ggplot2",
  "jsonlite",
  "R6"
))

### Executar o aplicativo

shiny::runApp("R/UGI_user_EN.R")

## Script Python (linha de comando)

### Requisitos
- Python >= 3.7
- pip (gerenciador de pacotes)

### Instalar pacotes

pip install pandas numpy scikit-learn matplotlib seaborn

### Executar a versão em inglês

python python/UGI_user_EN.py

### Executar a versão em português

python python/UGI_user_PT.py

## Verificar instalação

Para testar se tudo está funcionando, execute o script Python e insira uma localidade de exemplo (ex.: população 10.000, densidade 500 pessoas/km², distância 10 km). Você deverá ver uma pontuação UGI entre 0 e 100.

[⬅️ Voltar para Início](Home)