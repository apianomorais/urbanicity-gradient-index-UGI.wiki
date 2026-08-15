# Tutorial: Usando o Aplicativo Shiny (R)

Este tutorial orienta você no cálculo do UGI para uma nova localidade usando o aplicativo interativo Shiny.

## Passo 1: Iniciar o aplicativo

Abra o R ou RStudio e execute:

shiny::runApp("R/UGI_user_EN.R")

O aplicativo abrirá no seu navegador.

## Passo 2: Inserir informações básicas

No painel "Basic Information", preencha:

- Nome da localidade: ex., "Springfield"
- Tamanho populacional: ex., 15000
- Densidade populacional: ex., 350 (pessoas/km²)
- Distância até o centro urbano: ex., 8 (km)

## Passo 3: Avaliar infraestrutura

Navegue pelas abas (Economia, Saúde, Transporte, etc.) e para cada item selecione "Sim" se presente, "Não" se ausente.

O aplicativo Shiny usa automaticamente os pesos derivados da PCA a partir do conjunto de calibração.

## Passo 4: Calcular o UGI

Clique no botão "Calculate UGI Score". O aplicativo calculará a pontuação e exibirá:

- A pontuação final do UGI (0–100)
- Classificação (Rural, Semiurbano, Urbano, Altamente Urbano)
- Detalhamento dos componentes (população, densidade, distância, infraestrutura)
- Resumo da infraestrutura por categoria
- Gráficos e tabelas

## Passo 5: Baixar os resultados

Clique no botão "Download Results (JSON)" para salvar os resultados em um arquivo JSON para uso posterior.

## Exemplo de saída

Para uma localidade com:
- População: 15.000
- Densidade: 350/km²
- Distância: 8 km
- Infraestrutura: maioria dos serviços básicos presentes (escolas, posto de saúde, mercado público, etc.)

A pontuação UGI pode ficar em torno de 45–55, indicando uma transição de Semiurbano para Urbano.

[⬅️ Voltar para Início](Home)