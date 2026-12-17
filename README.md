# Monitor Macroeconómico de Commodities

Dashboard interactivo en Excel con extracción automatizada en Python para el seguimiento de tendencias, volatilidad y correlaciones de **cobre, oro y petróleo WTI**.

## Arquitectura del proyecto

1. **Extracción y ETL (`ETL_Cotizaciones.ipynb`):** Script en Python (`yfinance`, `pandas`) que descarga las cotizaciones históricas desde Yahoo Finance, limpia los datos y exporta la base estructurada a `Fact_Cotizaciones_Automatizada.xlsx`.
2. **Transformación (Power Query):** Limpieza, tipado y consolidación de las series temporales desde el archivo local generado por Python.
3. **Modelado (Power Pivot):** Esquema de estrella que separa la tabla de hechos (precios diarios) de las dimensiones (calendario y activos).
4. **Métricas en DAX:**
   - **Variación interanual (YoY)** para tendencia de largo plazo.
   - **SMA 30 días** y **Bandas de Bollinger** para detectar rupturas y picos de volatilidad.
   - **Índice Base 100** para comparar el rendimiento acumulado de activos con distintas escalas de precio.
   - **Correlación de Pearson** para evaluar el movimiento conjunto entre commodities.
5. **Visualización (`Monitor_Macro_Dashboard.xlsx`):** Panel interactivo con segmentadores de fecha y activo, tarjetas de KPIs, gráficos técnicos y mapa de calor de correlaciones.

## Cómo actualizar los datos

1. Ejecutar todas las celdas de `ETL_Cotizaciones.ipynb` para actualizar `Fact_Cotizaciones_Automatizada.xlsx`.
2. Cerrar el archivo de datos generado.
3. Abrir `Monitor_Macro_Dashboard.xlsx` e ir a **Datos > Actualizar todo**.

## Tecnologías utilizadas
- **Python:** `yfinance`, `pandas`, Jupyter Notebook
- **Excel:** Power Query, Power Pivot, DAX, Tablas y Gráficos Dinámicos
