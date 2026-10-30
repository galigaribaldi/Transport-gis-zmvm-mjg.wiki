# Reglas de rutas

Estas reglas protegen el funcionamiento de los proyectos de **Tableau** (`tableau/workbooks/*.twb`) y **QGIS** (`maps/projects/*.qgz`). Si un archivo de esta página se mueve, se renombra o se borra, algún proyecto deja de abrir sus datos.

> **Antes y después de mover, renombrar o borrar cualquier archivo del repo, ejecuta `make check-paths`.** El comando lee cada `.twb` y cada `.qgz` y termina con error si falta un archivo que usan. No necesita servidores ni modifica nada.

## R1 · Tableau guarda rutas absolutas

Cada fuente de datos de un `.twb` apunta a una ruta completa, por ejemplo:

```
/Users/hcabrera/Documents/Personal_Documents/Transport-gis-zmvm-mjg/tableau/exports/geo/lineas.geojson
```

- No renombres el repo ni las carpetas de la lista de abajo.
- **Si clonas el repo en otra ruta**, al abrir el workbook Tableau pedirá ubicar cada archivo: *Data → Edit Data Source → (archivo) → Browse*. `make check-paths` resuelve las rutas contra la carpeta actual, así que sirve para comprobar que los archivos están en su lugar aunque la ruta absoluta sea otra.
- **Para cambiar una fuente**, usa *Data → Replace Data Source* y luego *Replace References* campo por campo. Después revisa los filtros, que se restablecen a «All», los alias y los colores.
- **Las copias de escenario de viz04** (`_scenario_mb`, `_scenario_metro`) se generan con `make workbooks` a partir del workbook base. Las de viz05 (Garibelt) se hacen a mano.

## R2 · QGIS guarda rutas relativas

Las capas de los `.qgz` se guardan relativas a `maps/projects/` (`../../data/processed/...`). Por eso:

- Los proyectos deben quedarse en `maps/projects/`. Si mueves un `.qgz` a otra carpeta, todas sus rutas se rompen.
- Al agregar una capa nueva, confirma que el proyecto guarde rutas relativas: *Project → Properties → General → Save paths: Relative*.
- Si QGIS avisa que hay capas no disponibles al abrir un proyecto, usa *Handle Unavailable Layers* y vuelve a ejecutar `make check-paths`.

## R3 · `tableau/` también es fuente de QGIS

Varios mapas de QGIS leen archivos que viven dentro de `tableau/`:

| Carpeta | Proyectos QGIS que la usan |
|---|---|
| `tableau/exports/geo/` | `tesis-2026-2`, `garibelt_escenario_mb`, `garibelt_escenario_metro`, `garibelt_comparativo` |
| `tableau/connectors/VFTModel/exports/` | `tesis-2026-2` |
| `tableau/exports/data/garibelt/escenario-*/` | `garibelt_comparativo` (cobertura por demarcación) |

Una limpieza de `tableau/` puede romper mapas de QGIS. Revisa siempre las dos herramientas.

## R4 · Nombres de escenario: no los unifiques

Cada carpeta usa su propia convención, y los scripts y proyectos dependen de esos nombres exactos:

| Carpeta | Red actual | Anillo MB | Anillo Metro |
|---|---|---|---|
| `tableau/exports/geo/` y `tableau/connectors/VFTModel/exports/` | (raíz) | `scenario_mb/` | `scenario_metro/` |
| `data/processed/garibelt/` | (raíz) | `scenario-mb/` | `scenario-metro/` |
| `tableau/exports/data/garibelt/` | `escenario-base/` | `escenario-mb/` | `escenario-metro/` |
| Archivos CSV y GeoJSON | `_baseline` | `_scenario_mb` · `_mb` | `_scenario_metro` · `_metro` |
| Puertos VFTModel / Apimetro | 8000 / 8080 | 8001 / 8083 | 8002 / 8084 |

## R5 · Archivos intermedios del pipeline

Algunos archivos no los abre ningún proyecto, pero los leen los scripts de `utils/` para generar los que sí se usan. No son huérfanos:

| Archivo | Lo lee |
|---|---|
| `tableau/exports/geo/{,scenario_*/}df_puntos.geojson` | `export_garibelt_csv.py` (distribución de DI) |
| `tableau/exports/geo/scenario_*/fc_puntos.geojson` | `export_garibelt_csv.py`, `export_tableau_tables.py`, `prepare_garibelt_layers.py` |
| `tableau/connectors/VFTModel/exports/scenario_*/{df_puntos,fc_hubs}.geojson` | `export_tableau_tables.py`, `verify_routes.py` |
| `tableau/connectors/VFTModel/exports/{,scenario_*/}cobertura_por_alcaldia.geojson` | `prepare_garibelt_layers.py`, `export_garibelt_csv.py` |
| `data/processed/garibelt/{,scenario-*/}perfil_nodos_*.geojson` | `compare_garibelt_scenarios.py` |
| `utils/data/routes_raw_*.json` (ignorados) | `generate_exports.py --only-linestrings` |

Además se conservan como **histórico**, aunque hoy nada los consuma:
- `tableau/connectors/VFTModel/exports/**/cobertura_800m.geojson`, que genera `make export-layers`.
- `data/processed/scenarios/VFTOutput_scenario_*.gpkg`, que genera `make export-all`.

## R6 · Dependencias fuera del repo

| Dependencia | Para qué |
|---|---|
| `~/Documents/My Tableau Repository/Datasources/federated.*.hyper` | Extracto activo del WDC de Apimetro en los tres viz04 Apimetro y en la plantilla |
| Servidor WDC (`make serve` o `tableau/geo_proxy/`) | Refrescar ese extracto |
| `../VFTModel/notebooks/ASSETS/t_distribucion/` | Distribución de t_ij para `analysis/notebooks/graficas_cap6.ipynb` |
| APIs de VFTModel (8000–8002) y Apimetro (8080, 8083, 8084) | Solo para regenerar datos con `make export-all`; los proyectos abren sin ellas |

Los `.twb` de VFTModel conservan referencias a extractos `.hyper` **desactivados**: `make check-paths` los marca con `·`. No se usan al abrir el workbook.

## Rutas en uso por proyecto

Lista generada con `python3 utils/check_paths.py --protegidas`. Hay que regenerarla cuando se agrega o se quita una fuente.

**`data/processed/`**

| Archivo | Lo usa |
|---|---|
| `Cobertura800m.gpkg` | coloquio-2026-2, tesis-2026-2 |
| `FactorDesviacion.gpkg` | coloquio-2026-2 |
| `FuerzaCapilar.gpkg` | coloquio-2026-2 |
| `InfraEstructura.gpkg` | coloquio-2026-2, tesis-2026-2 |
| `LimitesPoliticos.gpkg` | coloquio-2026-2, garibelt_comparativo, garibelt_escenario_mb, garibelt_escenario_metro, garibelt_red_actual, tesis-2026-2, vft_indicadores |
| `MedioFisicoNatural.gpkg` | coloquio-2026-2, tesis-2026-2 |
| `PoligonosEdoMex.gpkg` | coloquio-2026-2, tesis-2026-2 |
| `Transporte.gpkg` | coloquio-2026-2, garibelt_comparativo, garibelt_escenario_mb, garibelt_escenario_metro, garibelt_red_actual, tesis-2026-2, vft_indicadores |
| `VFTOutput.gpkg` | vft_indicadores |
| `Vialidades.gpkg` | coloquio-2026-2, tesis-2026-2 |

**`data/processed/garibelt/`**

| Archivo | Lo usa |
|---|---|
| `b_puntos_top.geojson` | garibelt_comparativo, garibelt_escenario_mb, garibelt_escenario_metro, garibelt_red_actual |
| `cobertura_garibelt.geojson` | garibelt_comparativo, garibelt_escenario_mb, garibelt_escenario_metro, garibelt_red_actual |
| `comparativo/cambio_banda.geojson` | garibelt_comparativo |
| `comparativo/cobertura_delta.geojson` | garibelt_comparativo |
| `comparativo/delta_bv.geojson` | garibelt_comparativo |
| `fc_puntos_garibelt.geojson` | garibelt_comparativo, garibelt_escenario_mb, garibelt_escenario_metro, garibelt_red_actual |
| `perfil_nodos_baseline.geojson` | garibelt_comparativo, garibelt_red_actual |
| `scenario-mb/b_puntos_top_mb.geojson` | garibelt_comparativo, garibelt_escenario_mb |
| `scenario-mb/cobertura_garibelt_mb.geojson` | garibelt_escenario_mb |
| `scenario-mb/fc_puntos_garibelt_mb.geojson` | garibelt_comparativo, garibelt_escenario_mb |
| `scenario-mb/perfil_nodos_mb.geojson` | garibelt_escenario_mb |
| `scenario-metro/b_puntos_top_metro.geojson` | garibelt_comparativo, garibelt_escenario_metro |
| `scenario-metro/cobertura_garibelt_metro.geojson` | garibelt_escenario_metro |
| `scenario-metro/fc_puntos_garibelt_metro.geojson` | garibelt_comparativo, garibelt_escenario_metro |
| `scenario-metro/perfil_nodos_metro.geojson` | garibelt_escenario_metro |

**`tableau/connectors/VFTModel/`**

| Archivo | Lo usa |
|---|---|
| `exports/cobertura_por_alcaldia.geojson` | dashboard_viz04_red_vftmodel |
| `exports/df_por_alcaldia.geojson` | dashboard_viz04_red_vftmodel, tesis-2026-2 |
| `exports/df_puntos.geojson` | tesis-2026-2 |
| `exports/fc_hubs.geojson` | tesis-2026-2 |
| `exports/scenario_mb/cobertura_por_alcaldia.geojson` | dashboard_viz04_red_vftmodel_scenario_mb |
| `exports/scenario_mb/df_por_alcaldia.geojson` | dashboard_viz04_red_vftmodel_scenario_mb |
| `exports/scenario_mb/wdc_df_puntos.csv` | dashboard_viz04_red_vftmodel_scenario_mb |
| `exports/scenario_mb/wdc_fc_hubs.csv` | dashboard_viz04_red_vftmodel_scenario_mb |
| `exports/scenario_mb/wdc_fc_puntos.csv` | dashboard_viz04_red_vftmodel_scenario_mb |
| `exports/scenario_mb/wdc_t_escalar.csv` | dashboard_viz04_red_vftmodel_scenario_mb |
| `exports/scenario_metro/cobertura_por_alcaldia.geojson` | dashboard_viz04_red_vftmodel_scenario_metro |
| `exports/scenario_metro/df_por_alcaldia.geojson` | dashboard_viz04_red_vftmodel_scenario_metro |
| `exports/scenario_metro/wdc_df_puntos.csv` | dashboard_viz04_red_vftmodel_scenario_metro |
| `exports/scenario_metro/wdc_fc_hubs.csv` | dashboard_viz04_red_vftmodel_scenario_metro |
| `exports/scenario_metro/wdc_fc_puntos.csv` | dashboard_viz04_red_vftmodel_scenario_metro |
| `exports/scenario_metro/wdc_t_escalar.csv` | dashboard_viz04_red_vftmodel_scenario_metro |
| `exports/wdc_df_puntos.csv` | dashboard_viz04_red_vftmodel |
| `exports/wdc_fc_hubs.csv` | dashboard_viz04_red_vftmodel |
| `exports/wdc_fc_puntos.csv` | dashboard_viz04_red_vftmodel |
| `exports/wdc_t_escalar.csv` | dashboard_viz04_red_vftmodel |

**`tableau/connectors/apimetro/`**

| Archivo | Lo usa |
|---|---|
| `apimetro_wdc.html` | PlantillaBase_Dashboard_VerdeEsmeralda, dashboard_viz04_red_apimetro, dashboard_viz04_red_apimetro_scenario_mb, dashboard_viz04_red_apimetro_scenario_metro |

**`tableau/exports/data/`**

| Archivo | Lo usa |
|---|---|
| `demanda_alcaldia.csv` | PlantillaBase_Dashboard_VerdeEsmeralda, dashboard_viz04_red_apimetro, dashboard_viz04_red_apimetro_scenario_mb, dashboard_viz04_red_apimetro_scenario_metro |
| `garibelt/comparativo/bv_comparativo.csv` | dashboard_viz05_garibelt_comparativo |
| `garibelt/comparativo/kpi_comparativo.csv` | dashboard_viz05_garibelt_comparativo |
| `garibelt/escenario-base/b_ranking_baseline.csv` | dashboard_viz05_garibelt_baseline |
| `garibelt/escenario-base/garibelt_perfil_baseline.csv` | dashboard_viz05_garibelt_baseline |
| `garibelt/escenario-mb/b_ranking_scenario_mb.csv` | dashboard_viz05_garibelt_comparativo, dashboard_viz05_garibelt_scenario_mb |
| `garibelt/escenario-mb/cobertura_alcaldias_scenario_mb.csv` | garibelt_comparativo |
| `garibelt/escenario-mb/garibelt_perfil_scenario_mb.csv` | dashboard_viz05_garibelt_comparativo, dashboard_viz05_garibelt_scenario_mb |
| `garibelt/escenario-metro/b_ranking_scenario_metro.csv` | dashboard_viz05_garibelt_scenario_metro |
| `garibelt/escenario-metro/cobertura_alcaldias_scenario_metro.csv` | garibelt_comparativo |
| `garibelt/escenario-metro/garibelt_perfil_scenario_metro.csv` | dashboard_viz05_garibelt_scenario_metro |

**`tableau/exports/geo/`**

| Archivo | Lo usa |
|---|---|
| `b_puntos.geojson` | dashboard_viz04_red_vftmodel, tesis-2026-2 |
| `cobertura_estaciones.geojson` | dashboard_viz04_red_vftmodel |
| `df_rutas_lineas.geojson` | dashboard_viz04_red_vftmodel |
| `fc_puntos.geojson` | tesis-2026-2 |
| `lineas.geojson` | PlantillaBase_Dashboard_VerdeEsmeralda, dashboard_viz04_red_apimetro, garibelt_escenario_mb, garibelt_escenario_metro |
| `poligonos.geojson` | PlantillaBase_Dashboard_VerdeEsmeralda, dashboard_viz04_red_apimetro |
| `scenario_mb/anillo_mb.geojson` | garibelt_comparativo, garibelt_escenario_mb |
| `scenario_mb/b_puntos.geojson` | dashboard_viz04_red_vftmodel_scenario_mb |
| `scenario_mb/cobertura_estaciones.geojson` | dashboard_viz04_red_vftmodel_scenario_mb |
| `scenario_mb/df_rutas_lineas.geojson` | dashboard_viz04_red_vftmodel_scenario_mb |
| `scenario_mb/lineas.geojson` | dashboard_viz04_red_apimetro_scenario_mb |
| `scenario_mb/poligonos.geojson` | dashboard_viz04_red_apimetro_scenario_mb, garibelt_comparativo |
| `scenario_metro/anillo_metro.geojson` | garibelt_comparativo, garibelt_escenario_metro |
| `scenario_metro/b_puntos.geojson` | dashboard_viz04_red_vftmodel_scenario_metro |
| `scenario_metro/cobertura_estaciones.geojson` | dashboard_viz04_red_vftmodel_scenario_metro |
| `scenario_metro/df_rutas_lineas.geojson` | dashboard_viz04_red_vftmodel_scenario_metro |
| `scenario_metro/lineas.geojson` | dashboard_viz04_red_apimetro_scenario_metro |
| `scenario_metro/poligonos.geojson` | dashboard_viz04_red_apimetro_scenario_metro, garibelt_comparativo |
