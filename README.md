# Hi, I'm Josue Bernal 👋

### Business Planning Partner · scenario planning · capacity planning · analytics automation

I turn raw operational data into plans that finance and operations can trust: scenario forecasts,
staffing plans and reporting pipelines — built as tested, documented code instead of fragile spreadsheets.

🇪🇸 *[Versión en español abajo](#-en-español).*

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?logo=duckdb&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?logo=postgresql&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?logo=microsoftexcel&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query-F2C811?logo=powerbi&logoColor=black)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?logo=plotly&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)

---

## What I do

- **Scenario planning & budgeting** — forecasts of active subjects and activities under Pessimistic,
  Conservative and Optimistic scenarios, with annual and multi-year tables ready for the budget cycle.
- **Capacity planning** — translate activity forecasts into FTE by site, role and month using
  country-specific business-day calendars, and show where hiring gaps open up.
- **Reporting automation** — replace manual refreshes with Python + DuckDB pipelines that deliver in
  seconds and flag data problems before they reach a report.
- **Governance of numbers** — every change is validated against reference figures and an automated
  old-vs-new comparison, and documented so anyone can audit where a number comes from.

## Featured projects

The first one is a complete planning case, invented from end to end. The other four are clean-room
re-implementations of production work. All five use synthetic data and fictional names.

| Project | The question it answers | Stack |
|---|---|---|
| [**clinical-planning-database**](https://github.com/josuebernalr49-source/clinical-planning-database) | How much will next year bring, and who do we need? A million-row database, the SQL that answers and the budget that comes out ([open it in your browser](https://josuebernalr49-source.github.io/clinical-planning-database/) · [read the memo](https://github.com/josuebernalr49-source/clinical-planning-database/blob/main/docs/budget-2027.md)) | SQL · DuckDB · Excel · DuckDB-Wasm |
| [**clinical-ops-etl**](https://github.com/josuebernalr49-source/clinical-ops-etl) | How do we get *one trusted activity table* out of messy exports from four sites? | pandas · DuckDB · Parquet · pytest |
| [**enrollment-scenario-forecast**](https://github.com/josuebernalr49-source/enrollment-scenario-forecast) | How many active subjects per study, month and year — under each scenario? ([live dashboard](https://josuebernalr49-source.github.io/enrollment-scenario-forecast/dashboard/)) | pandas · Plotly · Streamlit · Excel |
| [**workforce-capacity-planner**](https://github.com/josuebernalr49-source/workforce-capacity-planner) | How many people does each scenario need — where and when? | pandas · holidays · DuckDB |
| [**pipeline-regression-harness**](https://github.com/josuebernalr49-source/pipeline-regression-harness) | Did the refactor change any reported number? | pandas · pytest · GitHub Actions |

```mermaid
flowchart LR
    A["Messy exports<br/>CTMS · CRM · trackers"] --> B["clinical-ops-etl<br/>one trusted activity table"]
    B --> C["enrollment-scenario-forecast<br/>active subjects × scenario"]
    B --> D["workforce-capacity-planner<br/>FTE by site · role · month"]
    C --> E["Budget &<br/>operations reviews"]
    D --> E
    F["pipeline-regression-harness<br/>old vs new: 0 unexplained diffs"] -. guards .-> B
    G[("clinical-planning-database<br/>the whole case in SQL")] --> E
    G -. "same numbers" .-> C
    G -. "same numbers" .-> D
```

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://josuebernalr49-source.github.io/clinical-planning-database/"><img src="https://raw.githubusercontent.com/josuebernalr49-source/clinical-planning-database/main/docs/img/explorer.png" alt="Web page: why 2026 revenue missed the budget, with its waterfall chart and the SQL behind it (synthetic data)"></a>
      <br><sub><b>clinical-planning-database</b> · 26 business questions in SQL (opens the web explorer)</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://josuebernalr49-source.github.io/enrollment-scenario-forecast/dashboard/"><img src="https://raw.githubusercontent.com/josuebernalr49-source/enrollment-scenario-forecast/main/docs/img/forecast_scenarios.png" alt="Line chart: actual active subjects up to November 2026, then Pessimistic, Conservative and Optimistic projections to 2031 (synthetic data)"></a>
      <br><sub><b>enrollment-scenario-forecast</b> · actuals + three scenarios (opens the live dashboard)</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/josuebernalr49-source/clinical-ops-etl"><img src="https://raw.githubusercontent.com/josuebernalr49-source/clinical-ops-etl/main/docs/img/executed_by_month.png" alt="Line chart: executed activities per month for four fictional sites, 2021 to 2026 (synthetic data)"></a>
      <br><sub><b>clinical-ops-etl</b> · executed activities per site and month</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/josuebernalr49-source/workforce-capacity-planner"><img src="https://raw.githubusercontent.com/josuebernalr49-source/workforce-capacity-planner/main/docs/img/03_fte_by_scenario.png" alt="Line chart: network FTE needed under three scenarios against current headcount, 2027 to 2031 (synthetic data)"></a>
      <br><sub><b>workforce-capacity-planner</b> · FTE needed vs current headcount</sub>
    </td>
  </tr>
</table>

## Impact highlights (production work, anonymized)

| | Result |
|---|---|
| ⏱️ Speed | Single-site pipeline **124 s → ~10 s** (−92%); full reporting suite **~215 s → ~105 s** |
| 🧮 Scale | **~1M+ activity records** and **~20k subjects** consolidated across 4 sites on every run |
| ✅ Trust | A full refactor validated with **97 automated comparisons — 0 unexplained differences** |
| 🔍 Data quality | Recovered **~11.6k rows** that a mixed-format date bug was dropping silently; date failures **27.5% → 0%** |
| 📅 Planning | Code-based holiday calendars for 4 countries replaced a manual sheet that disagreed in **231 site-months** |
| 📊 Budget | Active subjects per study, month and year under 3 scenarios; removed a **~32% overstatement** caused by a cancelled study |

## How I work

1. **Business rule first.** Every number has a written definition agreed with whoever consumes it
   (for example, *"active in the year = active at the start + new entries"*, confirmed with finance).
2. **Never fail silently.** Rows that are dropped, unmapped or unparsable are counted and reported.
3. **Validate every change.** Reference figures plus an old-vs-new comparison before anything is shared.
4. **Document for the next person.** Each module has its rules, maintenance tasks, reference figures
   and a change history.

---

## 🇪🇸 En español

### Business Planning Partner · planeación por escenarios · planeación de capacidad · automatización analítica

Convierto datos operativos en planes en los que finanzas y operaciones pueden confiar: proyecciones por
escenario, planes de personal y procesos de reportería construidos como código probado y documentado, no
como hojas de cálculo frágiles.

### Qué hago

- **Planeación por escenarios y presupuesto:** proyecciones de sujetos activos y de actividades en
  escenarios Pesimista, Conservador y Optimista, con tablas anuales y multianuales listas para el presupuesto.
- **Planeación de capacidad:** paso de la proyección de actividades a FTE por centro, cargo y mes con
  calendarios de días hábiles de cada país, y muestro dónde se abren brechas de contratación.
- **Automatización de reportería:** reemplazo actualizaciones manuales por procesos en Python + DuckDB que
  entregan en segundos y avisan de problemas de datos antes de que lleguen a un reporte.
- **Gobierno de las cifras:** cada cambio se valida contra cifras de referencia y una comparación
  automática entre la versión anterior y la nueva, y queda documentado para que cualquiera pueda auditar
  de dónde sale un número.

### Proyectos destacados

El primero es un caso completo de planeación, inventado de principio a fin. Los otros cuatro son
re-implementaciones desde cero de trabajo real. Los cinco usan datos sintéticos y nombres ficticios.

| Proyecto | La pregunta que responde |
|---|---|
| [**clinical-planning-database**](https://github.com/josuebernalr49-source/clinical-planning-database/blob/main/README.es.md) | ¿Cuánto traerá el próximo año y a quién necesitamos? Una base de un millón de filas, el SQL que responde y el presupuesto que sale de ella ([ábrela en tu navegador](https://josuebernalr49-source.github.io/clinical-planning-database/?lang=es) · [lee el memo](https://github.com/josuebernalr49-source/clinical-planning-database/blob/main/docs/budget-2027.es.md)) |
| [**clinical-ops-etl**](https://github.com/josuebernalr49-source/clinical-ops-etl) | ¿Cómo obtener *una sola tabla confiable* de actividades a partir de exportaciones desordenadas de cuatro centros? |
| [**enrollment-scenario-forecast**](https://github.com/josuebernalr49-source/enrollment-scenario-forecast) | ¿Cuántos sujetos activos habrá por estudio, mes y año en cada escenario? ([tablero en vivo](https://josuebernalr49-source.github.io/enrollment-scenario-forecast/dashboard/)) |
| [**workforce-capacity-planner**](https://github.com/josuebernalr49-source/workforce-capacity-planner) | ¿Cuántas personas necesita cada escenario, dónde y cuándo? |
| [**pipeline-regression-harness**](https://github.com/josuebernalr49-source/pipeline-regression-harness) | ¿La nueva versión cambió alguna cifra reportada? |

### Resultados destacados (trabajo real, anonimizado)

| | Resultado |
|---|---|
| ⏱️ Velocidad | Proceso de un centro de **124 s a ~10 s** (−92 %); toda la reportería de **~215 s a ~105 s** |
| 🧮 Escala | **Más de 1 millón de actividades** y **~20 mil sujetos** consolidados de 4 centros en cada corrida |
| ✅ Confianza | Una reestructuración completa validada con **97 comparaciones automáticas: 0 diferencias sin explicar** |
| 🔍 Calidad de datos | Recuperé **~11.6 mil filas** que un error de fechas con formatos mezclados descartaba en silencio; fechas fallidas de **27.5 % a 0 %** |
| 📅 Planeación | Calendarios de feriados en código para 4 países reemplazaron una hoja manual que difería en **231 meses-centro** |
| 📊 Presupuesto | Sujetos activos por estudio, mes y año en 3 escenarios; eliminé una **sobreestimación de ~32 %** causada por un estudio cancelado |

### Cómo trabajo

1. **Primero la regla de negocio.** Cada cifra tiene una definición escrita y acordada con quien la usa
   (por ejemplo, *"sujetos activos en el año = activos al inicio + ingresos"*, confirmada con finanzas).
2. **Nada falla en silencio.** Las filas descartadas, sin cruce o ilegibles se cuentan y se reportan.
3. **Cada cambio se valida.** Cifras de referencia y comparación entre versiones antes de compartir algo.
4. **Documento para quien sigue.** Cada módulo tiene sus reglas, tareas de mantenimiento, cifras de
   referencia e historial de cambios.
