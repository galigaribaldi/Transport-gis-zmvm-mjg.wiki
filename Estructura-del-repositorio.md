# Estructura del repositorio

```
Transport-gis-zmvm-mjg/
├── Makefile                 ← orquestador: exportar datos, copiar workbooks, verificar (make help)
├── requirements.txt         ← dependencias Python
├── setup/                   ← instalación de fuentes (install_fonts.sh / .bat)
├── utils/                   ← scripts Python de exportación y verificación
├── data/
│   └── processed/           ← capas GIS listas para QGIS (Git LFS)
├── maps/                    ← todo lo de QGIS
│   ├── projects/            ← proyectos .qgz
│   ├── templates/           ← plantillas de layout .qpt
│   ├── fonts/               ← TTF estáticos para que los layouts se vean igual en todo sistema
│   └── exports/pdf/         ← mapas exportados
├── tableau/                 ← todo lo de Tableau
│   ├── workbooks/           ← .twb
│   ├── templates/           ← plantilla .twb, paleta .tps y guías de diseño
│   ├── connectors/          ← WDC y tablas exportadas de VFTModel
│   ├── exports/             ← geo/, data/, pdf/, img/, web/
│   ├── geo_proxy/           ← servidor del WDC de Apimetro
│   └── scripts/             ← scripts auxiliares de Tableau
├── analysis/
│   └── notebooks/           ← notebooks de gráficas (p. ej. graficas_cap6.ipynb) y su salida
└── NOTES/                   ← notas de trabajo (se migran a esta wiki)
```

## `data/processed/` · capas para QGIS

| Contenido | Origen | Lo usa |
|---|---|---|
| `LimitesPoliticos`, `Transporte`, `InfraEstructura`, `MedioFisicoNatural`, `Vialidades`, `PoligonosEdoMex` `.gpkg` | Capas base (INEGI, datos abiertos CDMX) | Proyectos QGIS |
| `Cobertura800m`, `FactorDesviacion`, `FuerzaCapilar`, `VFTOutput` `.gpkg` | Exportaciones históricas de VFTModel | `tesis-2026-2`, `coloquio-2026-2`, `vft_indicadores` |
| `garibelt/{,scenario-mb/,scenario-metro/}` | `make export-layers` y `make export-garibelt-layers` | Proyectos `garibelt_*` |
| `garibelt/comparativo/` | `make export-comparativo` | `garibelt_comparativo` |
| `scenarios/VFTOutput_scenario_*.gpkg` | `make export-all` | Histórico; ningún proyecto lo carga |
| `styles/Fase1/*.qml` | Estilos de capa guardados | Biblioteca de estilos para cargar a mano |
| `PoligonoEstudio1.gpkg` | Polígono de la región de estudio | Ningún proyecto lo carga hoy |

## `tableau/` · datos y workbooks

| Carpeta | Contenido | Lo genera |
|---|---|---|
| `workbooks/` | `.twb` de los dashboards | Tableau Desktop; las copias viz04 de escenario con `make workbooks` |
| `exports/geo/{,scenario_mb/,scenario_metro/}` | GeoJSON de VFTModel (b_puntos, fc_puntos, df_*, cobertura_estaciones) y de Apimetro (lineas, poligonos, anillo_*) | `make export-all`, `make export-lineas` |
| `connectors/VFTModel/exports/{,scenario_*/}` | `wdc_*.csv` (tablas planas) y GeoJSON por demarcación | `make export-tableau-tablas`, `make export-layers` |
| `exports/data/garibelt/escenario-*/` y `comparativo/` | CSV de la Clasificación Garibelt y comparativos | `make export-garibelt-csv-all`, `make export-comparativo` |
| `exports/data/demanda_alcaldia.csv` | Afluencia por alcaldía | `tableau/scripts/build_demanda_alcaldia.py` |
| `exports/pdf/` | Dashboards y gráficas exportados | Tableau Desktop |
| `exports/img/`, `exports/web/` | PNG y enlaces de Tableau Public | Reservados |
| `connectors/apimetro/apimetro_wdc.html` + `geo_proxy/` | WDC de Apimetro (viz04 Apimetro) | — |
| `connectors/VFTModel/vft_wdc.html` | WDC de VFTModel | Histórico: viz04 VFTModel ya lee CSV |

## `utils/` · scripts

| Script | Qué hace | Target de make |
|---|---|---|
| `generate_exports.py` | GeoJSON de VFTModel por escenario | `export-baseline`, `export-mb`, `export-metro` |
| `export_routes_raw.py` | Muestra de rutas O-D con geometría | `export-rutas-raw` |
| `prepare_garibelt_layers.py` | Capas Garibelt para QGIS | `export-garibelt-layers` |
| `export_garibelt_csv.py` | CSV Garibelt para Tableau | `export-garibelt-csv-all` |
| `compare_garibelt_scenarios.py` | Datos comparativos (QGIS y Tableau) | `export-comparativo` |
| `export_tableau_tables.py` | Tablas `wdc_*.csv` (sustituyen al WDC) | `export-tableau-tablas`, `tableau-check` |
| `copy_workbook_scenario.py` | Copias de escenario de los viz04 | `workbooks` |
| `verify_routes.py` | Consistencia de rutas O-D | `verify-step-3` |
| `check_paths.py` | Rutas de todos los `.twb` y `.qgz` | `check-paths` |
| `wiki_descargables.py` | Página [Descargables](Descargables) y comandos `gh release` pendientes | — |

## Qué no se versiona

Lo indica `.gitignore`:
- Extractos `.hyper` y `.tde`, archivos temporales de Tableau (`.twbr`, `.~*.twb*`) y workbooks empaquetados (`.twbx`).
- Auxiliares de QGIS: `.qgd`, `.bak` y `.lock`.
- `.venv/`, `__pycache__/`, `.env` (pero sí `.env.example`).
- `utils/data/*.json`: rutas O-D crudas, que se regeneran.
