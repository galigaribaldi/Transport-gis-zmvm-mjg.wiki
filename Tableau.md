# Tableau

Tableau produce los **dashboards y las gráficas estadísticas**: cuánto cambia cada indicador. No hace mapas, que van en [QGIS](QGIS).

## Workbooks

| Workbook | Contenido | Fuentes (Live salvo indicación) | Copias de escenario |
|---|---|---|---|
| `dashboard_viz04_red_apimetro[_scenario_*].twb` | Red Apimetro: afluencia, jerarquía, calidad de servicio | WDC `apimetro_wdc.html` (**extracto**), `exports/geo/**/{lineas,poligonos}.geojson`, `exports/data/demanda_alcaldia.csv` | `make workbooks` |
| `dashboard_viz04_red_vftmodel[_scenario_*].twb` | Indicadores VFTModel: B(v), FC, DI, cobertura, T | `connectors/VFTModel/exports/**/wdc_*.csv` y `*_por_alcaldia.geojson`, `exports/geo/**/{b_puntos,cobertura_estaciones,df_rutas_lineas}.geojson` | `make workbooks` |
| `dashboard_viz05_garibelt_{baseline,scenario_mb,scenario_metro}.twb` | Clasificación Garibelt por escenario: KPI, Clasificación, Espectro, Betweenness | `exports/data/garibelt/escenario-*/{b_ranking,garibelt_perfil}_*.csv` | **A mano** |
| `dashboard_viz05_garibelt_comparativo.twb` | Comparativo Caso 1 · 2 · 3 | `exports/data/garibelt/comparativo/{kpi,bv}_comparativo.csv` | — |
| `templates/PlantillaBase_Dashboard_VerdeEsmeralda.twb` | Plantilla de diseño | Las mismas que viz04 Apimetro | — |

## Abrir un workbook

1. `make check-paths`: todas las fuentes deben aparecer con ✓.
2. Abrir el `.twb` en Tableau Desktop. Las fuentes en Live leen el CSV o GeoJSON actual.
3. **Solo para viz04 Apimetro**, si hay que refrescar el extracto: levantar Apimetro y `make serve`, y luego *Data → (fuente) → Extract → Refresh*.
4. **Si el repo está en otra ruta** (ver [Reglas de rutas](Reglas-de-rutas), R1): *Data → (fuente) → Edit Data Source → Browse* y elegir el mismo archivo dentro del repo.

## Cambiar la fuente de una hoja sin romperla

1. Agregar la nueva fuente: *Data → New Data Source → Text file / Spatial file*.
2. *Data → Replace Data Source*, de la vieja a la nueva.
3. Revisar los campos con «!»: clic derecho → *Replace References*, **campo por campo**. Tableau no los empareja solo.
4. Revisar después de cada reemplazo:
   - Los **filtros**, que vuelven a «All» o a un Top N fijo.
   - Los **alias** y los **colores** de las dimensiones.
   - Los **campos calculados** que comparan valores. Tras un *pivot*, los valores toman el caption del campo, por ejemplo «Bv Baseline», y no el nombre de la columna del CSV.
5. Quitar la fuente vieja solo cuando ninguna hoja la use. Hazlo **una fuente a la vez**; borrar todas de golpe hace que se pierdan configuraciones de las hojas.
6. `make check-paths`.

## Copias por escenario

| Workbooks | Cómo se copian | Por qué |
|---|---|---|
| viz04 (Apimetro, VFTModel) | `make workbooks` (`utils/copy_workbook_scenario.py`): sustituye rutas `exports/geo` → `exports/geo/scenario_*`, `VFTModel/exports` → `VFTModel/exports/scenario_*` y los puertos WDC de Apimetro | Las hojas son idénticas; solo cambian las fuentes |
| viz05 (Garibelt) | **A mano**: copiar el `.twb` base, cambiar las rutas de los 2 CSV y revisar los textos que citan cifras | Los textos de cada escenario se ajustan a mano y `make` los sobrescribiría |

- Corrige siempre el workbook **base** antes de `make workbooks`, porque las copias se sobrescriben.
- **No edites el XML de un `.twb` con Tableau abierto.** Al guardar, Tableau sobrescribe los cambios. Cierra Tableau, edita y vuelve a abrir.
- Los `.twb` de viz05 usan fin de línea **CRLF**; si los editas con un script, conserva los bytes originales.

## Diseño

- **Plantilla.** `tableau/templates/PlantillaBase_Dashboard_VerdeEsmeralda.twb` y la paleta `VerdeEsmeralda.tps`. Las guías están en `templates/guia_dashboard.md` y `templates/guia_single_chart.md`.
- **Estructura de un dashboard.** Encabezado verde `#008250`, franja `#FFBA08`, pie de fuente gris y panel lateral con «Explicación» y «Hallazgo».
- **Colores fijos por categoría.** Asígnalos explícitamente con *Edit Colors*, para que no cambien al filtrar.
- **Etiquetas de dos niveles en barras.** Usa un eje dual con la etiqueta secundaria dentro de la barra.
- **Fuente al pie.** «Fuente: INEGI · Portal de Datos Abiertos CDMX · Apímetro · VFTModel · Elaboración propia».

## Exportar

| Destino | Ruta |
|---|---|
| PDF por fuente | `tableau/exports/pdf/{Apimetro,VFTModel}/{Dashboards,UniGrafica}/` |
| PDF Garibelt | `tableau/exports/pdf/Clasificacion_Garibelt/{Red_Actual,MB_scenario,Metro_scenario,Comparativo_Base_MB_Metro}/` |
| PNG | `tableau/exports/img/` |
| Tableau Public | Enlace o *embed* en `tableau/exports/web/` |

Usa *File → Export As PDF*, con el tamaño del dashboard fijo (por ejemplo 1122 × 794) y sin barras de desplazamiento visibles. Ajusta las hojas con *Fit → Entire View*. Los nombres siguen [Convenciones de nombres](Convenciones-de-nombres).
