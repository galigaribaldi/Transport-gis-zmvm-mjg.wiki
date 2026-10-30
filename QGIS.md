# QGIS

QGIS produce los **mapas**: dónde cambia cada indicador. Las tablas y las gráficas estadísticas van en [Tableau](Tableau), nunca dentro de un layout de QGIS.

## Proyectos

Todos están en `maps/projects/` y guardan rutas **relativas** (`../../`).

| Proyecto | Para qué | Capas principales |
|---|---|---|
| `garibelt_red_actual.qgz` | Clasificación Garibelt, Caso 1 | `data/processed/garibelt/*.geojson`, `Transporte`, `LimitesPoliticos` |
| `garibelt_escenario_mb.qgz` | Garibelt y propuesta, Caso 2 | `garibelt/` y `garibelt/scenario-mb/`, `tableau/exports/geo/lineas.geojson`, `scenario_mb/anillo_mb.geojson` |
| `garibelt_escenario_metro.qgz` | Garibelt y propuesta, Caso 3 | Ídem, con `scenario-metro` y `anillo_metro` |
| `garibelt_comparativo.qgz` | Comparativos entre casos | `garibelt/comparativo/`, `anillo_*`, `poligonos` de escenario, CSV de cobertura de `tableau/exports/data/garibelt/` |
| `tesis-2026-2.qgz` | Mapas de la red actual para la tesis | `.gpkg` base, `Cobertura800m`, `tableau/exports/geo/{b_puntos,fc_puntos}`, `tableau/connectors/VFTModel/exports/{df_*,fc_hubs}` |
| `vft_indicadores.qgz` | Indicadores VFTModel (histórico) | `VFTOutput.gpkg` |
| `coloquio-2026-2.qgz` | Coloquio 2026-2 (histórico, se conserva) | `.gpkg` base, `FactorDesviacion`, `FuerzaCapilar` y la plantilla `Modificados/` |

Para la lista completa de archivos por proyecto: `python3 utils/check_paths.py`.

## Configuración inicial

1. Clona el repo con Git LFS instalado. Las capas `.gpkg` están en LFS.
2. Instala las fuentes con `setup/install_fonts.sh` (Linux o macOS) o `setup/install_fonts.bat` (Windows, como administrador). Los layouts usan Open Sans ExtraBold y Condensed Bold estáticos de `maps/fonts/`; con la versión variable de Open Sans, QGIS avisa al abrir y cambia la tipografía.
3. `make check-paths` y luego abre el proyecto.

## Agregar una capa

1. Pon el archivo en `data/processed/` o genéralo con un target del Makefile. No lo pongas fuera del repo.
2. *Layer → Add Layer*. Confirma en *Project → Properties → General* que **Save paths** esté en *Relative*.
3. Guarda el estilo en el proyecto. Si es reutilizable, expórtalo también como `.qml` en `data/processed/styles/`.
4. `make check-paths`.

## Estilos con y sin etiquetas: Named Styles y Map Themes

Un *Map Theme* captura el **estilo con nombre** activo de cada capa, no el estado del menú de etiquetas. Para alternar etiquetas entre temas:

1. Configura la capa, por ejemplo con etiquetas activadas.
2. Clic derecho → *Styles → Add…* → nombre, por ejemplo `metro_con_etiquetas`.
3. Repite para el otro estado, por ejemplo `metro_sin_etiquetas`.
4. Para cambiar de estado, haz siempre **clic en el nombre del estilo** en *Styles*, no en el menú desplegable.
5. Guarda el tema: panel de capas → ojo → *Add Theme…*.

Ejemplo en `garibelt_escenario_mb.qgz`: temas `Anillo_Extendido` (con etiquetas) y `Anillo_Base` (sin ellas).

## Layouts y plantillas

- **Plantillas.** Están en `maps/templates/` como `PlantillaBase_<Paleta>_<Horizontal|Vertical>.qpt`. La principal de la tesis es **VerdeEsmeralda**.
- **Nuevo layout.** *Project → New Print Layout → Add Items from Template*.
- **Textos que citan cifras.** Los cuadros de descripción no se actualizan con los datos. Al regenerar, compáralos con los valores vigentes antes de exportar.
- **Red actual.** Se rotula con el año de sus datos, «Red Actual (2025)».

## Exportar

| Destino | Ruta |
|---|---|
| Red actual y propuestas | `maps/exports/pdf/Scenarios/{Red_Actual,Propuesta_MB,Propuesta_Metro}/…` |
| Clasificación Garibelt | `maps/exports/pdf/Clasificacion_Garibelt/{Red_actual,Scenario_MB,Scenario_Metro}/` |
| Comparativos | `maps/exports/pdf/Clasificacion_Garibelt/Comparativo/` |

Usa *Layout → Export as PDF*. Los nombres siguen [Convenciones de nombres](Convenciones-de-nombres).
