# Transport-gis-zmvm-mjg

Repositorio de cartografía (**QGIS**) y visualización estadística (**Tableau**) de la tesis *Transportes Anillares y su importancia en la CDMX y ZMVM* (Maestría en Urbanismo, UNAM FES Acatlán, 2026-2). También sirve de **plantilla de referencia** para futuros proyectos de QGIS y Tableau: estructura de carpetas, convenciones de nombres, flujo de datos y reglas para no romper los proyectos.

## Qué hace este repo

```
Apimetro (red GTFS)  ─┐
                      ├─► make export-all ─► GeoJSON / CSV / GPKG ─┬─► Tableau (.twb) ─► tableau/exports/pdf/
VFTModel (indicadores)┘                                            ├─► QGIS (.qgz)    ─► maps/exports/pdf/
                                                                   └─► notebooks     ─► analysis/notebooks/output/
                                                                                              │
                                                                                 ../TesisUrbanismo (LaTeX)
```

- **Apimetro** y **VFTModel** son repos hermanos que exponen APIs locales. Este repo **no** calcula indicadores: los descarga, los guarda en disco y los visualiza.
- **Tableau** produce los dashboards y las gráficas estadísticas, que muestran *cuánto* cambia un indicador.
- **QGIS** produce los mapas, que muestran *dónde* cambia.
- La tesis solo incluye los PDF y PNG ya exportados.

## Empieza aquí

| Si quieres… | Lee |
|---|---|
| Entender qué hay en cada carpeta | [Estructura del repositorio](Estructura-del-repositorio) |
| Mover, renombrar o borrar algo sin romper nada | [Reglas de rutas](Reglas-de-rutas) |
| Nombrar un proyecto, un export o un escenario nuevo | [Convenciones de nombres](Convenciones-de-nombres) |
| Regenerar los datos desde las APIs | [Flujo de datos](Flujo-de-datos) |
| Abrir, editar o exportar un workbook | [Tableau](Tableau) |
| Abrir, editar o exportar un mapa | [QGIS](QGIS) |
| Descargar mapas, dashboards y gráficas | [Descargables](Descargables) |

## Reglas de oro

1. **`make check-paths` antes y después de cualquier cambio de archivos.** Lee todos los `.twb` y `.qgz` y avisa si falta algo.
2. **Tableau guarda rutas absolutas y QGIS rutas relativas.** No muevas los proyectos ni las carpetas de datos. Ver [Reglas de rutas](Reglas-de-rutas).
3. **Un caso, un color, un nombre.** Los escenarios se llaman siempre igual dentro de cada carpeta. Ver [Convenciones de nombres](Convenciones-de-nombres).
4. **Los datos se regeneran, no se editan a mano.** Si un número está mal, se corrige en Apimetro o VFTModel y se vuelve a ejecutar `make export-all`.
5. **Los binarios grandes van en Git LFS.** Eso incluye `.gpkg` y los PDF y PNG de exports; ver `.gitattributes`.

## Casos de estudio de la tesis

| Caso | Escenario | Puertos VFTModel / Apimetro |
|---|---|---|
| Caso 1 — Red actual (2025) | `baseline` | 8000 / 8080 |
| Caso 2 — Anillo Metrobús | `scenario_mb` | 8001 / 8083 |
| Caso 3 — Anillo Metro | `scenario_metro` | 8002 / 8084 |

## Requisitos

- QGIS 4.x, con las fuentes de `maps/fonts/` instaladas mediante `setup/install_fonts.sh` (Linux y macOS) o `setup/install_fonts.bat` (Windows).
- Tableau Desktop 2026.x.
- Python 3.9 o superior con un entorno virtual `.venv/` y `pip install -r requirements.txt`.
- Git LFS (`git lfs install`) antes de clonar.
- Para regenerar datos: Apimetro y VFTModel corriendo en sus puertos. Los proyectos abren sin ellos.
