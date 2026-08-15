# Dataset Description

This page describes the calibration dataset (`complete_data.csv`) used to derive PCA weights for the Urbanicity Gradient Index (UGI).

---

## File Location

The dataset is located at:
data/complete_data.csv


---

## Dataset Overview

The dataset contains **100 localities** spanning the full urbanization spectrum:

| Locality Type | Count |
|---------------|-------|
| Rural and peri-urban communities | 27 |
| Small towns | 19 |
| Medium-sized cities | 23 |
| Large cities (including the 20 most populous globally) | 31 |
| **Total** | **100** |

---

## Column Descriptions

| Column Name | Type | Description |
|-------------|------|-------------|
| `Localities` | Character | Name of the locality (e.g., Tokyo, São Paulo, rural village) |
| `Population Size` | Integer | Total number of inhabitants |
| `Population Density` | Numeric | People per square kilometer (people/km²) |
| `Distance to Town` | Numeric | Straight-line distance to the nearest municipal seat (km) |
| `Factory` | Binary (0/1) | Industrial facilities present |
| `Supermarket` | Binary (0/1) | Large retail stores present |
| `Public Market` | Binary (0/1) | Municipal/public markets present |
| `Street Market` | Binary (0/1) | Street vendors/periodic markets present |
| `Grocery/Corner shop` | Binary (0/1) | Small local stores present |
| `Bank` | Binary (0/1) | Banking services present |
| `Drugstore` | Binary (0/1) | Pharmacies/drug stores present |
| `Hospital` | Binary (0/1) | Hospital facilities present |
| `ICU` | Binary (0/1) | Intensive Care Units present |
| `Health Centre` | Binary (0/1) | Basic health centers present |
| `Mobile Medical Service` | Binary (0/1) | Mobile health services present |
| `Private Health Service` | Binary (0/1) | Private healthcare facilities present |
| `Local Airport (<10 km)` | Binary (0/1) | Small airport within 10km |
| `Medium Airport (<20 km)` | Binary (0/1) | Medium airport within 20km |
| `Large Airport (< 30 km)` | Binary (0/1) | Major airport within 30km |
| `Public transportation` | Binary (0/1) | Buses, metro, public transit present |
| `Private transportantion` | Binary (0/1) | Taxis, ride services present |
| `Paved roads` | Binary (0/1) | Paved road access present |
| `Treated Water` | Binary (0/1) | Treated water supply present |
| `Sewage Treatment` | Binary (0/1) | Sewage treatment system present |
| `Waste Collection` | Binary (0/1) | Garbage collection service present |
| `Power grid` | Binary (0/1) | Electrical grid connection present |
| `Internet Service` | Binary (0/1) | Internet connectivity present |
| `High-Speed Internet` | Binary (0/1) | High-speed internet (broadband) present |
| `Mobile Service` | Binary (0/1) | Mobile phone coverage present |
| `Postal Service` | Binary (0/1) | Postal/mail services present |
| `Recreation Facilities` | Binary (0/1) | Parks, recreational areas present |
| `Gastronomy Facilities` | Binary (0/1) | Restaurants, food services present |
| `Sports Facilities` | Binary (0/1) | Sports complexes, gyms present |
| `Religious Centres` | Binary (0/1) | Churches, religious facilities present |
| `Security Infrastructure` | Binary (0/1) | Police, security services present |
| `Elementary School` | Binary (0/1) | Primary education facilities present |
| `Secondary School` | Binary (0/1) | Secondary education facilities present |
| `University` | Binary (0/1) | Higher education institutions present |

---

## Data Sources

Data were collected from multiple sources:

- **Brazilian rural and peri-urban communities**: Direct observation and community surveys (collaborative research with local partners).
- **Ceará (Brazil) small and medium cities**: Municipal profiles from IPECE (Instituto de Pesquisa e Estratégia Econômica do Ceará, 2017).
- **Large cities**: IBGE (Instituto Brasileiro de Geografia e Estatística, 2022) and demographic analysis from Cox (2023).

---

## Handling Missing Columns

If any infrastructure column is missing from your CSV, the scripts will automatically fill it with `0` (absent). The column names must match **exactly** those listed above.

---

[⬅️ Back to Home](Home)