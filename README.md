# Módulo 2 — Data Science aplicada a People Analytics

Notebooks de Google Colab del **Módulo 2: Data Science** del programa de People Analytics (Tec de Monterrey). El módulo usa un caso de negocio ficticio —la empresa **NovaTech**— para recorrer un proyecto de ciencia de datos de principio a fin: desde el análisis exploratorio hasta el machine learning y la presentación de resultados.

> **No necesitas instalar nada ni saber programar.** Los datos de NovaTech se generan solos dentro de cada notebook y cada actividad ofrece una vía **con código** (Python) y una vía **sin código** (Sheets, Power BI, GigaSheet o ChatGPT).

## Cómo empezar

Consulta [`COMO_USAR_EN_COLAB.md`](COMO_USAR_EN_COLAB.md) para el paso a paso. En resumen:

1. Entra a [colab.research.google.com](https://colab.research.google.com) con tu cuenta de Google.
2. **Archivo → Subir notebook** y elige el `.ipynb` que quieras (empieza por `2_0`).
3. **Archivo → Guardar una copia en Drive** para conservar tu trabajo.
4. **Entorno de ejecución → Ejecutar todo**.

## Orden de los notebooks

| # | Notebook | Tema |
|---|----------|------|
| 2.0 | [`2_0_Bienvenida_Primeros_Pasos.ipynb`](2_0_Bienvenida_Primeros_Pasos.ipynb) | Bienvenida y primeros pasos en Colab |
| 2.1 | [`2_1_EDA.ipynb`](2_1_EDA.ipynb) | Análisis exploratorio de datos (EDA) |
| 2.2 | [`2_2_Estadistica.ipynb`](2_2_Estadistica.ipynb) | Estadística descriptiva e inferencial |
| 2.3 | [`2_3_Machine_Learning.ipynb`](2_3_Machine_Learning.ipynb) | Modelos de clasificación (predicción de rotación) |
| 2.4 | [`2_4_Datos_Sinteticos.ipynb`](2_4_Datos_Sinteticos.ipynb) | Generación y validación de datos sintéticos |
| 2.5 | [`2_5_Hibrido_Code_NoCode.ipynb`](2_5_Hibrido_Code_NoCode.ipynb) | Flujo híbrido code / no-code |
| 2.6 | [`2_6_Capstone_Reto.ipynb`](2_6_Capstone_Reto.ipynb) | Capstone: integra todo el módulo (= el Reto) |

**Solución de referencia del facilitador:** [`Reto_Solucion_Brecha_Salarial.ipynb`](Reto_Solucion_Brecha_Salarial.ipynb) — análisis completo de la brecha salarial por género.

### Mix & Match (con código o sin código)

Cada actividad incluye una celda **🔀 Mix & Match**: el mismo resultado puede obtenerse con Python (celda de abajo) **o** sin código con Google Sheets, Power BI, GigaSheet o ChatGPT Advanced Data Analysis. Combina las vías como prefieras.

## Datos

El caso NovaTech sigue un esquema **bronze → silver → gold**. Diccionario completo en [`diccionario_datos.csv`](diccionario_datos.csv).

| Archivo | Descripción |
|---------|-------------|
| `rrhh_novatech_bronze.csv` | Datos crudos de RRHH |
| `rrhh_novatech_silver.csv` | Datos limpios y procesados |
| `compensaciones_novatech.csv` | Datos de compensación / salarios |
| `diccionario_datos.csv` | Diccionario de variables |
| `novatech_para_powerbi.csv` | Dataset listo para Power BI |
| `novatech_predicciones_rotacion.csv` | Predicciones de rotación del modelo |
| `novatech_top20_riesgo_alto.csv` | Top 20 colaboradores con mayor riesgo de rotación |
| `novatech_resumen_departamentos.csv` / `novatech_resumen_powerbi.csv` | Resúmenes agregados |
| `capstone_predicciones_gold.csv` | Predicciones finales del capstone |

> Variable objetivo del módulo: **`rotacion`** (1 = el colaborador se fue, 0 = permanece).

Puedes subir los CSV directamente a una herramienta low-code (GigaSheet, Power BI, Sheets) o a ChatGPT si prefieres no usar los notebooks.

### Figuras

Los archivos `fig_*.png`, `boxplot*.png`, `outliers_salarios.png` y `plan_remediacion.png` son gráficas generadas por los notebooks (distribuciones, correlaciones, métricas de modelos, dashboard ejecutivo, etc.) y se incluyen como referencia visual.

## Qué vas a aprender

- Explorar y limpiar un dataset real de RRHH (EDA).
- Aplicar estadística descriptiva e inferencial para detectar patrones (p. ej. brecha salarial).
- Entrenar y evaluar modelos de machine learning para **predecir la rotación** de personal.
- Generar y validar **datos sintéticos** cuando los datos reales son sensibles o escasos.
- Combinar herramientas **code y no-code** en un flujo de trabajo realista.
- Integrar todo en un **proyecto capstone** orientado a decisiones de negocio.
