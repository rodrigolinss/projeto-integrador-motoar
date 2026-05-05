# MotoAR — Qualidade do Ar em Brasília

Projeto Integrador de análise e previsão da qualidade do ar no Distrito Federal,
combinando dados oficiais do **INMET** (estações automáticas, 2025) com leituras
de **sensores IQAir** distribuídos pela cidade (Brasília, Escola 115 Norte,
Finatec, UnB Odisseia Gama).

O projeto entrega:

- pipeline de tratamento dos dados brutos;
- análise exploratória (EDA + LCA + cruzamentos);
- modelo preditivo de PM2.5 (XGBoost);
- dashboard web em React + TypeScript com exportação do relatório em PDF.

## Integrantes

- Rodrigo Lins
- Vitor Nascimento
- Alessandra
- Giovanna
- Rafael M.

## Estrutura do repositório

```
projeto-integrador-motoar/
├── ESTACOES AUTOMATICAS _ DADOS BRUTO 2025.xlsx   # dados brutos INMET
├── iqair_data.csv                                 # dados brutos IQAir
├── motoar_pipeline.py                             # pipeline de limpeza/preparação
├── build_data.py                                  # gera o data_export.json para o front
├── motoar_app.py / motoar_app2.py                 # apps de análise (Streamlit/Dash)
├── data_export.json                               # agregações usadas pelo dashboard
├── motoair_app.html                               # protótipo HTML standalone
├── motoar_eda_lca.html                            # relatório de EDA + LCA
├── motoar_relatorio.html                          # relatório final em HTML
├── data/
│   ├── clean/
│   │   ├── iqair_clean.csv
│   │   ├── iqair_clean.parquet
│   │   └── pipeline_report.json
│   ├── EDA + LCA + Cruzamentos.pdf
│   ├── motoar_relatorio_completo.pdf
│   └── xgb_model.pkl                              # modelo treinado (XGBoost)
└── motoar-web/                                    # dashboard React + Vite
    ├── src/
    ├── public/
    ├── package.json
    └── vite.config.ts
```

## Dados utilizados

| Fonte | Cobertura | Variáveis principais |
|-------|-----------|----------------------|
| INMET — estações automáticas 2025 | DF, dados horários | PM2.5, PM10, NO₂, CO, O₃, SO₂, chuva, status |
| IQAir | 4 sensores em Brasília | AQI, PM2.5, temperatura, umidade, vento |

A limpeza descarta registros com `Status PM25` inválido e aplica clipes de
faixa para reduzir outliers de sensores. As séries são agregadas por hora,
dia e estação climática (Chuva / Seca / Transição).

## Modelo preditivo

Treinado em `build_data.py` sobre os dados INMET tratados.

- **Algoritmo:** XGBoost (fallback automático para `GradientBoostingRegressor` se XGBoost não estiver disponível).
- **Features:** componentes cíclicas de hora/mês, indicador de estação seca, lags e médias móveis de PM2.5, acúmulo de chuva em 6h, NO₂ e CO.
- **Validação:** split 80/20, métricas MAE e R².

As métricas e a importância das features ficam serializadas em
`data_export.json` e exibidas no dashboard.

## Como executar

### Pipeline e modelo (Python)

Requisitos: Python 3.10+.

```bash
pip install pandas numpy scikit-learn xgboost openpyxl
python motoar_pipeline.py     # limpeza dos dados brutos
python build_data.py          # gera data_export.json com agregações + modelo
```

### Dashboard web (React + Vite)

Requisitos: Node 18+.

```bash
cd motoar-web
npm install
npm run dev                   # ambiente de desenvolvimento (Vite)
npm run build                 # build de produção
npm run preview               # serve o build localmente
```

O dashboard lê `motoar-web/src/data.json` (cópia do `data_export.json`) e
renderiza gráficos com Recharts. O botão **Exportar PDF** gera o relatório
completo via `html2pdf.js`.

## Entregáveis

- `data/EDA + LCA + Cruzamentos.pdf` — análise exploratória.
- `data/motoar_relatorio_completo.pdf` — relatório final consolidado.
- `motoar_relatorio.html` — versão web do relatório.
- `motoar-web/` — dashboard interativo.

## Licença

Uso acadêmico. Os dados brutos pertencem ao INMET e à IQAir e estão
incluídos apenas para fins de reprodução do trabalho.
