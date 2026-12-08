# Usurport — Acidentes nas Rodovias Federais da Bahia

Painel interativo que transforma os dados abertos de acidentes da Polícia Rodoviária Federal (PRF) em um mapa de risco das BRs que cortam a Bahia.

> **Status:** em desenvolvimento

## O problema

Os dados de acidentes da PRF são publicados em planilhas com dezenas de milhares de linhas, uma por pessoa envolvida. Do jeito que vêm, não mostram **onde** os acidentes se concentram, **o que** os causa nem **em que condições** acontecem. O Usurport agrupa essas ocorrências por trecho de rodovia e mostra os pontos críticos num mapa, para quem planeja viagens, fiscalização ou manutenção.

## Funcionalidades

- **Seleção por rodovia:** 18 BRs da Bahia (BR-101, BR-116, BR-242, BR-324, BR-407 e outras), cada uma em uma planilha própria.
- **Mapa de áreas de cobertura:** os pontos são agrupados em áreas de 10 km de raio, com centros a pelo menos 20 km de distância entre si (cálculo de distância pela fórmula de Haversine).
- **Classificação por cor:** azul (menos de 10 acidentes), amarelo (10 a 39), laranja (40 a 69) e vermelho (70 ou mais).
- **Detalhe de cada área:** total de acidentes, fatalidades, clima predominante e tipo de acidente mais frequente.
- **Visão geral da BR:** total de acidentes únicos (sem duplicar pessoas do mesmo acidente), total de fatalidades e gráfico de rosca com a distribuição por tipo de acidente.
- **Limpeza de dados:** coordenadas convertidas para número, descartadas quando vazias ou fora do território brasileiro.
- **Cache** dos dados por rodovia, com botão para limpar.

## Tecnologias

| Camada | Ferramentas |
|---|---|
| Linguagem | Python 3.10+ |
| Interface web | Streamlit |
| Dados | Pandas, NumPy |
| Mapas | Folium, streamlit-folium (OpenStreetMap) |
| Gráficos | Plotly Express |

## Dados

- `estradas_filtradas_ba.csv`: 34.879 registros de 2024 (01/01 a 31/12), filtrados para a Bahia. Cada linha é uma pessoa envolvida; a coluna `id` identifica o acidente (4.151 acidentes distintos).
- `planilhas_por_br/`: o mesmo conjunto dividido por rodovia (`BR_101.0.csv`, `BR_116.0.csv`...), que é o que o painel lê.
- Fonte: dados abertos da PRF (acidentes agrupados por pessoa). Separador `;`, codificação UTF-8.

## Estrutura

```
Usurport/
├── Estradas.py               # aplicação Streamlit (carga, agrupamento, mapa e gráficos)
├── estradas_filtradas_ba.csv # base consolidada da Bahia (2024)
├── planilhas_por_br/         # uma planilha por rodovia
└── requirements.txt
```

## Como executar

Pré-requisito: Python 3.10 ou superior.

```bash
git clone https://github.com/EvertonSantosBR/Usurport.git
cd Usurport

python -m venv .venv
# Windows: .venv\Scripts\activate
source .venv/bin/activate

pip install -r requirements.txt
streamlit run Estradas.py
```

O painel abre em `http://localhost:8501`. Escolha a rodovia na barra lateral.

## Demonstração

<!-- Substitua pelos prints do painel -->
| Mapa de áreas de risco | Distribuição por tipo de acidente |
|---|---|
| ![Mapa](docs/mapa.png) | ![Gráfico](docs/grafico.png) |

## Próximos passos

- Filtros por período, tipo de veículo e fase do dia.
- Pré-calcular as áreas de cobertura para reduzir o tempo de carga das rodovias maiores.
- Atualizar a base com os anos seguintes da PRF.

## Autor

**Everton Ferreira dos Santos** — [LinkedIn](https://www.linkedin.com/in/evertonferreira7/) · [GitHub](https://github.com/EvertonSantosBR)
