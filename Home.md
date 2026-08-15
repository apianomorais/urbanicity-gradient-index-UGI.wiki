# 🌍 Urbanicity Gradient Index (UGI) – Bem-vindo / Welcome

---

## 🇧🇷 Em Português

Bem-vindo à Wiki da Calculadora do Índice de Gradiente de Urbanicidade (IGU).

Esta ferramenta implementa o IGU, uma medida contínua (0–100) de urbanicidade que supera as limitações das classificações binárias urbano-rurais.

### 📚 Links Rápidos (Português)

- [Guia de Instalação](Instalacao)
- [Tutorial: Aplicativo Shiny (R)](Tutorial-R-PT)
- [Tutorial: Script Python](Tutorial-Python-PT)

### 🎯 O que é o IGU?

O IGU integra quatro dimensões:

- **Tamanho populacional** – função sigmoide (máx. 40 pontos)
- **Densidade populacional** – função exponencial (máx. 10 pontos)
- **Distância até centros urbanos** – decaimento linear (máx. 10 pontos)
- **Desenvolvimento de infraestrutura** – soma ponderada de 37 variáveis em 7 domínios (máx. 40 pontos)

Os pesos são derivados empiricamente usando **Análise de Componentes Principais (PCA)** a partir de um conjunto de calibração com 100 localidades (de rurais a megacidades).

### 📖 Citação

Se você usar esta ferramenta em sua pesquisa, cite:

> Rangel, J.M.L., Morais, A.F. & Ramos, M.A. Beyond binary urban-rural classifications: a continuous urbanicity gradient index. *Front. Urban Rural Plan.* **4**, 18 (2026).  
> [https://doi.org/10.1007/s44243-026-00089-2](https://doi.org/10.1007/s44243-026-00089-2)

---

## 🇬🇧 In English

Welcome to the Urbanicity Gradient Index (UGI) Calculator Wiki.

This tool implements the UGI, a continuous measure (0–100) of urbanicity that overcomes the limitations of binary urban-rural classifications.

### 📚 Quick Links (English)

- [Installation Guide](Installation)
- [Tutorial: Shiny App (R)](Tutorial-R)
- [Tutorial: Python CLI](Tutorial-Python)

### 🎯 What is the UGI?

The UGI integrates four dimensions:

- **Population size** – sigmoid function (max 40 points)
- **Population density** – exponential function (max 10 points)
- **Distance to urban centers** – linear decay (max 10 points)
- **Infrastructure development** – weighted sum of 37 variables across 7 domains (max 40 points)

Weights are derived empirically using **Principal Component Analysis (PCA)** from a calibration dataset of 100 localities (rural to megacities).

### 📖 Citation

If you use this tool in your research, please cite:

> Rangel, J.M.L., Morais, A.F. & Ramos, M.A. Beyond binary urban-rural classifications: a continuous urbanicity gradient index. *Front. Urban Rural Plan.* **4**, 18 (2026).  
> [https://doi.org/10.1007/s44243-026-00089-2](https://doi.org/10.1007/s44243-026-00089-2)

---

## 🔗 Links Gerais / General Links

- [Dataset](Dataset)
- [Methodology](Methodology)
- [FAQ](FAQ)
- [Contributing](Contributing)
- [Changelog](Changelog)

---

[⬅️ Repositório Principal / Main Repository](https://github.com/apianomorais/urbanicity-gradient-index-UGI)