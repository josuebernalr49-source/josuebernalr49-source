# Hola, soy Josue Bernal 👋

**Español** · [English](https://github.com/josuebernalr49-source/josuebernalr49-source/blob/main/README.en.md)

### Business Planning Partner · planeación por escenarios · planeación de capacidad · automatización analítica

Convierto datos operativos en planes en los que finanzas y operaciones pueden confiar: proyecciones por
escenario, planes de personal y procesos de reportería construidos como código probado y documentado, no
como hojas de cálculo frágiles.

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

## Qué hago

- **Planeación por escenarios y presupuesto:** proyecciones de sujetos activos y de actividades en
  escenarios Pesimista, Conservador y Optimista, con tablas anuales y multianuales listas para el presupuesto.
- **Planeación de capacidad:** paso de la proyección de actividades a FTE por centro, cargo y mes con
  calendarios de días hábiles de cada país, y muestro dónde se abren brechas de contratación.
- **Automatización de reportería:** reemplazo actualizaciones manuales por procesos en Python + DuckDB que
  entregan en segundos y avisan de problemas de datos antes de que lleguen a un reporte.
- **Gobierno de las cifras:** cada cambio se valida contra cifras de referencia y una comparación
  automática entre la versión anterior y la nueva, y queda documentado para que cualquiera pueda auditar
  de dónde sale un número.

## Proyectos destacados

El primero es un caso completo de planeación, inventado de principio a fin. Los otros cuatro son
re-implementaciones desde cero de trabajo real. Los cinco usan datos sintéticos y nombres ficticios.

| Proyecto | La pregunta que responde | Herramientas |
|---|---|---|
| [**clinical-planning-database**](https://github.com/josuebernalr49-source/clinical-planning-database/blob/main/README.es.md) | ¿Cuánto traerá el próximo año y a quién necesitamos? Una base de un millón de filas, el SQL que responde y el presupuesto que sale de ella ([ábrela en tu navegador](https://josuebernalr49-source.github.io/clinical-planning-database/?lang=es) · [lee el memo](https://github.com/josuebernalr49-source/clinical-planning-database/blob/main/docs/budget-2027.es.md)) | SQL · DuckDB · Excel · DuckDB-Wasm |
| [**clinical-ops-etl**](https://github.com/josuebernalr49-source/clinical-ops-etl/blob/main/README.es.md) | ¿Cómo obtener *una sola tabla confiable* de actividades a partir de exportaciones desordenadas de cuatro centros? | pandas · DuckDB · Parquet · pytest |
| [**enrollment-scenario-forecast**](https://github.com/josuebernalr49-source/enrollment-scenario-forecast/blob/main/README.es.md) | ¿Cuántos sujetos activos habrá por estudio, mes y año en cada escenario? ([tablero en vivo, en inglés](https://josuebernalr49-source.github.io/enrollment-scenario-forecast/dashboard/)) | pandas · Plotly · Streamlit · Excel |
| [**workforce-capacity-planner**](https://github.com/josuebernalr49-source/workforce-capacity-planner/blob/main/README.es.md) | ¿Cuántas personas necesita cada escenario, dónde y cuándo? | pandas · holidays · DuckDB |
| [**pipeline-regression-harness**](https://github.com/josuebernalr49-source/pipeline-regression-harness/blob/main/README.es.md) | ¿La nueva versión cambió alguna cifra reportada? | pandas · pytest · GitHub Actions |

```mermaid
flowchart LR
    A["Exportaciones desordenadas<br/>CTMS · CRM · hojas"] --> B["clinical-ops-etl<br/>una tabla confiable de actividades"]
    B --> C["enrollment-scenario-forecast<br/>sujetos activos × escenario"]
    B --> D["workforce-capacity-planner<br/>FTE por centro · cargo · mes"]
    C --> E["Presupuesto y<br/>revisiones de operaciones"]
    D --> E
    F["pipeline-regression-harness<br/>versión anterior frente a la nueva"] -. protege .-> B
    G[("clinical-planning-database<br/>el caso completo en SQL")] --> E
    G -. "mismas cifras" .-> C
    G -. "mismas cifras" .-> D
```

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://josuebernalr49-source.github.io/clinical-planning-database/?lang=es"><img src="https://raw.githubusercontent.com/josuebernalr49-source/clinical-planning-database/main/docs/img/explorer.es.png" alt="Página web: por qué el ingreso 2026 no llegó al presupuesto, con su gráfica de cascada y el SQL que la responde (datos sintéticos)"></a>
      <br><sub><b>clinical-planning-database</b> · 26 preguntas de negocio en SQL (abre el explorador web)</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/josuebernalr49-source/enrollment-scenario-forecast/blob/main/README.es.md"><img src="https://raw.githubusercontent.com/josuebernalr49-source/josuebernalr49-source/main/img/sujetos_activos.png" alt="Gráfica de líneas: sujetos activos reales hasta noviembre de 2026 y proyecciones pesimista, conservadora y optimista hasta 2031 (datos sintéticos)"></a>
      <br><sub><b>enrollment-scenario-forecast</b> · dato real y tres escenarios</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/josuebernalr49-source/clinical-ops-etl/blob/main/README.es.md"><img src="https://raw.githubusercontent.com/josuebernalr49-source/josuebernalr49-source/main/img/actividades_por_mes.png" alt="Gráfica de líneas: actividades ejecutadas por mes en cuatro centros ficticios, de 2021 a 2026 (datos sintéticos)"></a>
      <br><sub><b>clinical-ops-etl</b> · actividades ejecutadas por centro y mes</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/josuebernalr49-source/workforce-capacity-planner/blob/main/README.es.md"><img src="https://raw.githubusercontent.com/josuebernalr49-source/josuebernalr49-source/main/img/personal_por_escenario.png" alt="Gráfica de líneas: FTE que necesita la red en tres escenarios frente al personal actual, de 2027 a 2031 (datos sintéticos)"></a>
      <br><sub><b>workforce-capacity-planner</b> · FTE necesario frente al personal actual</sub>
    </td>
  </tr>
</table>

## Resultados destacados (trabajo real, anonimizado)

| | Resultado |
|---|---|
| ⏱️ Velocidad | Proceso de un centro de **124 s a ~10 s** (−92 %); toda la reportería de **~215 s a ~105 s** |
| 🧮 Escala | **Más de 1 millón de actividades** y **~20 mil sujetos** consolidados de 4 centros en cada corrida |
| ✅ Confianza | Una reestructuración completa validada con **97 comparaciones automáticas: 0 diferencias sin explicar** |
| 🔍 Calidad de datos | Recuperé **~11,6 mil filas** que un error de fechas con formatos mezclados descartaba en silencio; fechas fallidas de **27,5 % a 0 %** |
| 📅 Planeación | Calendarios de feriados en código para 4 países reemplazaron una hoja manual que difería en **231 meses-centro** |
| 📊 Presupuesto | Sujetos activos por estudio, mes y año en 3 escenarios; eliminé una **sobreestimación de ~32 %** causada por un estudio cancelado |

## Cómo trabajo

1. **Primero la regla de negocio.** Cada cifra tiene una definición escrita y acordada con quien la usa
   (por ejemplo, *"sujetos activos en el año = activos al inicio + ingresos"*, confirmada con finanzas).
2. **Nada falla en silencio.** Las filas descartadas, sin cruce o ilegibles se cuentan y se reportan.
3. **Cada cambio se valida.** Cifras de referencia y comparación entre versiones antes de compartir algo.
4. **Documento para quien sigue.** Cada módulo tiene sus reglas, tareas de mantenimiento, cifras de
   referencia e historial de cambios.
