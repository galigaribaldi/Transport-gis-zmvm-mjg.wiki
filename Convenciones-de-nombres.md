# Convenciones de nombres

Esta página registra **los nombres que existen hoy**. No se cambian: los proyectos de QGIS y Tableau, los scripts y la tesis dependen de ellos. Al final hay una **propuesta para proyectos nuevos** que corrige las inconsistencias sin tocar lo existente.

## Escenarios

| Caso | Nombre | Etiqueta en gráficas | Color |
|---|---|---|---|
| Caso 1 | `baseline` · `base` | Caso 1 (red actual) · Red Actual (2025) | Tableau: morado `#6f2585` · Cap. 6: gris `#7A7A7A` |
| Caso 2 | `scenario_mb` · `mb` | Caso 2 (Anillo MB) · Anillo MB | Tableau: rojo `#c8102e` · Cap. 6: ColorAcento `#F4B400` |
| Caso 3 | `scenario_metro` · `metro` | Caso 3 (Anillo Metro) · Anillo Metro | Tableau: naranja `#e5631a` · Cap. 6: ColorPrincipal `#003893` |

- La red actual se rotula con el año de sus datos, **2025**, y no con el año del cálculo.
- Cada conjunto de gráficas usa **un solo color fijo por caso**, definido una vez: en el `.twb` o en la celda de estilo del notebook.

### Escenario en rutas: cada carpeta tiene su convención

| Carpeta | Red actual | Anillo MB | Anillo Metro |
|---|---|---|---|
| `tableau/exports/geo/`, `tableau/connectors/VFTModel/exports/` | raíz | `scenario_mb/` | `scenario_metro/` |
| `data/processed/garibelt/` | raíz | `scenario-mb/` | `scenario-metro/` |
| `tableau/exports/data/garibelt/` | `escenario-base/` | `escenario-mb/` | `escenario-metro/` |
| `maps/exports/pdf/Clasificacion_Garibelt/` | `Red_actual/` | `Scenario_MB/` | `Scenario_Metro/` |
| `maps/exports/pdf/Scenarios/` | `Red_Actual/` | `Propuesta_MB/` | `Propuesta_Metro/` |
| `tableau/exports/pdf/Clasificacion_Garibelt/` | `Red_Actual/` | `MB_scenario/` | `Metro_scenario/` |
| Sufijo de archivo | `_baseline` · sin sufijo | `_scenario_mb` · `_mb` · `_MB` | `_scenario_metro` · `_metro` · `_Metro` |

## Proyectos y workbooks

| Tipo | Patrón | Ejemplos |
|---|---|---|
| Proyecto QGIS | `<tema>[_<escenario>].qgz` o `<entregable>-<semestre>.qgz` | `garibelt_red_actual.qgz`, `garibelt_escenario_mb.qgz`, `tesis-2026-2.qgz` |
| Workbook Tableau | `dashboard_viz<##>_<tema>[_scenario_<mb\|metro>].twb` | `dashboard_viz04_red_vftmodel_scenario_mb.twb`, `dashboard_viz05_garibelt_comparativo.twb` |
| Plantilla de layout | `PlantillaBase_<Paleta>_<Horizontal\|Vertical>.qpt` | `PlantillaBase_VerdeEsmeralda_Horizontal.qpt` |

## Exports

| Herramienta | Carpeta | Patrón de archivo |
|---|---|---|
| QGIS, indicadores | `maps/exports/pdf/Scenarios/<Escenario>/{Base_*,Indicadores_*}/` | `Mapa_<Tema>.pdf`, `Propuesta_<Base_Anillar\|Anillar_Extendido>_<MB\|Metro>.pdf` |
| QGIS, Garibelt | `maps/exports/pdf/Clasificacion_Garibelt/<Escenario>/` | `Clasificacion_Garibelt_<Tema>[_<MB\|Metro>].pdf` |
| QGIS, comparativo | `maps/exports/pdf/Clasificacion_Garibelt/Comparativo/` | `Comparativo_Garibelt_<Tema>.pdf` |
| Tableau, por fuente | `tableau/exports/pdf/<Apimetro\|VFTModel>/{Dashboards,UniGrafica}/` | `Dashboard_<Fuente>_<Año>_<Tema>.pdf`, `Grafica_<Fuente>_<Año>_<Tema>.pdf` |
| Tableau, Garibelt | `tableau/exports/pdf/Clasificacion_Garibelt/<Escenario>/` | `Dashboard_<KPI\|Clasificacion\|Espectro\|Betweenness>_<Escenario>.pdf` |
| Tableau, comparativo | `tableau/exports/pdf/Clasificacion_Garibelt/Comparativo_Base_MB_Metro/` | `Dashboard_Comparativo_<Tema>.pdf`, `Unigrafica_Comparativo_<Tema>.pdf` |
| Notebook | `analysis/notebooks/output/<capitulo>/` | `Grafica_<Indicador>_<Tema>.{pdf,png}` |

## Terminología en textos y gráficas

| Usar | No usar |
|---|---|
| Espectro MJG | Espectro Garibelt |
| Fuerza Capilar (FC) | Cᵢ, Alimentación Capilar |
| Centralidad de Intermediación B(v) | Betweenness, en textos para la tesis |
| jerarquía / orden | ranking |
| tiempo de referencia del modelo (85 min) | referencia CDMX, tiempo ideal |
| Apímetro, con tilde, en textos visibles | Apimetro, salvo en código y rutas |
| Intervalos 0–0.25 / 0.25–0.50 / 0.50–0.75 / 0.75–1.0 | Crítico / Débil / Aceptable / Idóneo, en las gráficas del Cap. 6 |

## Propuesta para proyectos nuevos

Para proyectos que se creen a partir de este repo. **No renombra lo existente.**

| Elemento | Propuesta |
|---|---|
| Escenario | Una sola forma en minúsculas con guion bajo, `baseline`, `scenario_<nombre>`, en **todas** las carpetas |
| Carpetas de export | `<herramienta>/exports/pdf/<Categoria>/<escenario>/` con el mismo escenario que los datos |
| Archivo exportado | `<Tipo>_<Tema>_<escenario>.pdf`, con `<Tipo>` ∈ `Mapa`, `Dashboard`, `Grafica` |
| Workbooks y proyectos | `<tipo>_<tema>_<escenario>.<ext>`; uno por escenario solo si cambian las fuentes |
