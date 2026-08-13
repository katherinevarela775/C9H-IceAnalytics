#  IceAnalytics

Limpieza de datos y analítica de producto sobre actividad de contenido generado por usuarios. Este proyecto procesa un dataset crudo de eventos (`product_activity.csv`), corrige problemas de calidad de datos, envía a cuarentena las filas irrecuperables, calcula métricas de engagement y exporta entregables auditables.

> **[English version](README.md)**

---

## Descripción general

En el dataset crudo cada fila es un **evento** (un post creado por un usuario), no un usuario en sí. `IceAnalytics` recorre un flujo completo de analítica en un único notebook de Jupyter (`analisis.ipynb`):

1. **Exploración inicial** — Se carga la data cruda y se inspeccionan dimensiones, tipos de datos, nulos, duplicados, frecuencias de valores y chequeos lógicos (posts anteriores al signup, `days_since_signup` inconsistentes, etc.).

2. **Limpieza profunda y estrategia de cuarentena** — Normalización de columnas categóricas, corrección de errores tipográficos mediante diccionarios de mapeo (`plan_type`, `post_category`, `device_type`), parseo de fechas y recálculo de `days_since_signup`. Las filas con errores duros (fechas no parseables, posts antes del signup, valores fuera de los diccionarios fijos) se envían a un archivo de **cuarentena** con su `reason_code`, manteniendo el análisis sin sesgos.

3. **Engagement y análisis de sesgos (evento vs. usuario)** — Métricas de engagement (votos) por plan, dispositivo, categoría y país, más la demostración del sesgo de promediar sobre filas/eventos en lugar de usuarios únicos (p. ej. `8.29` posts/usuario sobre filas vs. `4.31` sobre usuarios únicos).

4. **Comportamiento de la comunidad: concentración y tendencias** — Análisis del Top 1% de "Power Users" y tendencias mensuales/semanales de actividad y engagement.

5. **Auditoría final de métricas (crudo vs. limpio)** — Un `metrics_summary.csv` comparativo que hace transparente el impacto del proceso de limpieza.

6. **Bonus: visualización** — Boxplot + histograma que muestra la asimetría entre media y mediana de votos (outliers virales que arrastran el promedio).

7. **Product Decisions** — Recomendaciones basadas en evidencia (priorizar el segmento Mobile, programa de retención para Power Users, boost de visibilidad para creadores nuevos/promedio y nuevas métricas de tracking como tiempo de lectura y clasificación de votos).

---

## Contenido del repositorio

| Archivo | Descripción |
| --- | --- |
| `analisis.ipynb` | Notebook de Jupyter con todo el pipeline de análisis |
| `product_activity.csv` | Dataset crudo de entrada (8782 filas/eventos) |
| `clean_product_activity.csv` | Dataset limpio core (entregable exportado) |
| `quarantine_product_activity.csv` | Filas en cuarentena con su `reason_code` (entregable exportado) |
| `metrics_summary.csv` | Comparativa de métricas crudo vs. limpio (entregable exportado) |
| `requirements.txt` | Dependencias de Python |

---

## Requisitos

- Python 3.9+
- [Jupyter](https://jupyter.org/) (Notebook / Lab)
- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`

---

## Cómo ejecutarlo

1. Clona o descarga este repositorio y abre una terminal en la carpeta del proyecto.

2. Crea y activa un entorno virtual (recomendado):

   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # macOS / Linux
   source .venv/bin/activate
   ```

3. Instala las dependencias:

   ```bash
   pip install -r requirements.txt
   ```

4. Inicia Jupyter y abre `analisis.ipynb`:

   ```bash
   jupyter notebook
   ```

5. Ejecuta las celdas en orden (funciona con `Run All`). Al final obtendrás los tres entregables exportados (`clean_product_activity.csv`, `quarantine_product_activity.csv`, `metrics_summary.csv`).

> El notebook lee `product_activity.csv` desde la misma carpeta, así que asegúrate de que esté presente antes de ejecutar.

---

## Resultados clave (ejemplo)

- Filas crudas: `8782` → core limpio: `8511` (99 filas / 1.15% en cuarentena; 172 duplicados exactos removidos).
- Mismatches en `days_since_signup` vs. recálculo: `51.11%`.
- El Top 1% de usuarios (19 Power Users) genera el `5.79%` de los posts y atrae el `5.74%` de los votos.
- Promedio de posts/usuario: `8.29` calculado sobre eventos (con sesgo) vs. `4.31` sobre usuarios únicos (sin sesgo).
