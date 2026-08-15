# Tutorial: Usando o Script Python (linha de comando)

Este tutorial mostra como calcular o UGI usando o script Python por linha de comando.

## Passo 1: Abrir o terminal

Navegue até a pasta do projeto:

cd urbanicity-gradient-index-UGI

## Passo 2: Executar o script (versão em português)

python python/UGI_user_PT.py

Se preferir a versão em inglês:

python python/UGI_user_EN.py

## Passo 3: Inserir informações básicas

O script solicitará:

Inserir informações da localidade
------------------------------------------
Nome da localidade: Springfield
Tamanho populacional: 15000
Densidade populacional (pessoas/km²): 350
Distância até o centro urbano mais próximo (km): 8

## Passo 4: Avaliar infraestrutura

Para cada um dos 37 itens de infraestrutura, digite:

- 1 ou sim se presente
- 0 ou não se ausente
- Pressione Enter para "não"

Exemplo:

Infraestrutura Econômica
------------------------------------------
Fábrica (Instalações industriais presentes): 1
Supermercado (Grandes lojas de varejo): 0
Mercado Público (Mercados municipais/públicos): 1
...

## Passo 5: Visualizar os resultados

O script exibirá:

Pontuação final do UGI: 52.34/100
Classificação: Urbano

Além do detalhamento de cada componente.

## Passo 6: Salvar resultados (opcional)

Ao final, o script perguntará:

Salvar resultados em arquivo? (s/n):

Se você digitar s, um arquivo JSON com os resultados será salvo.

[⬅️ Voltar para Início](Home)