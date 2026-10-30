# Flujo de datos

Todo se orquesta con el `Makefile` de la raíz. `make help` lista los targets y `make guide` explica el flujo.

## Prerrequisitos

| Servicio | Repo | Puerto | Para qué |
|---|---|---|---|
| Apimetro (red actual) | `../Apimetro` | 8080 | Red GTFS, líneas y polígonos |
| Apimetro MB / Metro | `../Apimetro` | 8083 / 8084 | Red con el anillo |
| VFTModel (3 casos) | `../VFTModel` | 8000 / 8001 / 8002 | Indicadores (B(v), FC, DI, C, T) |

Solo hacen falta para **regenerar** datos. Para abrir los proyectos de QGIS o Tableau basta con los archivos del repo.

## Pasos

| Paso | Comando | Qué hace | Tiempo |
|---|---|---|---|
| 1 · Conexiones | `make check` | Verifica qué servicios responden | Segundos |
| 2 · Calentar grafos | `make warmup-all` | Precalcula T y B(v) en los 3 VFTModel, en paralelo | ~20 min la primera vez |
| 3 · Exportar | `make export-all` | Rutas O-D, GeoJSON VFTModel, líneas Apimetro, capas por demarcación, capas Garibelt, CSV Garibelt, comparativos y tablas `wdc_*.csv` | Varios minutos |
| 4 · Workbooks | `make workbooks` | Copia los viz04 (VFTModel y Apimetro) base a MB y Metro | Segundos |
| 5 · Verificar | `make verify` | Servicios, T, conteo de features, workbooks y rutas | Segundos |
| Siempre | `make check-paths` | Rutas de todos los `.twb` y `.qgz`, sin servicios | Segundos |

`make export-all` llama, en orden, a:

```
export-rutas-raw → export-baseline → export-mb → export-metro → export-lineas
→ export-layers → export-garibelt-layers → export-garibelt-csv-all
→ export-comparativo → export-tableau-tablas
```

## De dónde sale cada archivo

| Archivo | Lo escribe | Lo leen |
|---|---|---|
| `tableau/exports/geo/**/{b_puntos,fc_puntos,df_puntos,df_rutas_lineas,cobertura_estaciones}.geojson` | `generate_exports.py` | viz04 VFTModel, `tesis-2026-2.qgz`, scripts Garibelt |
| `tableau/exports/geo/**/{lineas,poligonos}.geojson` | `make export-lineas` (curl a Apimetro) | viz04 Apimetro, proyectos `garibelt_*` |
| `tableau/connectors/VFTModel/exports/**/*.geojson` | `make export-layers` | viz04 VFTModel, `tesis-2026-2.qgz`, scripts |
| `tableau/connectors/VFTModel/exports/**/wdc_*.csv` | `export_tableau_tables.py` | viz04 VFTModel |
| `data/processed/garibelt/**` | `make export-layers`, `prepare_garibelt_layers.py`, `compare_garibelt_scenarios.py` | Proyectos `garibelt_*` |
| `tableau/exports/data/garibelt/**` | `export_garibelt_csv.py`, `compare_garibelt_scenarios.py` | viz05 Garibelt, `garibelt_comparativo.qgz`, `graficas_cap6.ipynb` |

## Después de regenerar

1. `make verify` y `make check-paths`.
2. **Tableau.** Abrir cada `.twb`. Las fuentes en Live se actualizan solas; viz04 Apimetro necesita refrescar su extracto WDC con `make serve` corriendo. `make tableau-check` imprime los valores esperados para comparar.
3. **QGIS.** Abrir los `.qgz` y revisar que las capas carguen.
4. **Notebooks.** Ejecutar `analysis/notebooks/graficas_cap6.ipynb`. Verifica sus cifras de control antes de graficar.
5. Revisar los textos de los dashboards y layouts que citan cifras, porque no se actualizan solos, y volver a exportar los PDF.
6. **Descargables.** `python3 utils/wiki_descargables.py --comandos` imprime los `gh release upload … --clobber` de los PDF que cambiaron. Después regenera la página con `python3 utils/wiki_descargables.py --releases --out ../Transport-gis-zmvm-mjg.wiki/Descargables.md`.
