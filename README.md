# DataMiningIA_HaroldNaranjo

## Objetivo y pregunta central
Analizar las ventas de una tienda online de tecnología en Colombia.  
**Pregunta:** ¿Qué factores influyen más en las ventas y cómo varían según día de la semana y categoría de producto?

## Fuente de los datos
Dataset propio sintético de 350 filas (generado con Python + numpy seed 42).

## Proceso de limpieza
- Sin valores nulos ni duplicados.
- Variables creadas: fecha, categoria, producto, cantidad, precio_unitario, dia_semana, ciudad, total_venta, mes.
- Archivo: ventas_tecnologia_colombia.csv

## Técnicas de minería aplicadas
- Análisis exploratorio (groupby, describe, corr)
- Visualizaciones: barras, boxplot, histograma, barras agrupadas

## Resultados y conclusiones
- Categoría más vendida: **Smartphones** (376.765.000 COP)
- Día con más ventas: **Jueves** (232.670.000 COP)
- Ciudad con mayor ticket promedio: **Medellín**
- Total ventas: **1.116.090.000 COP**
- Insight clave: Los jueves son ideales para campañas y Bogotá concentra volumen.

## Limitaciones y recomendaciones futuras
- Datos sintéticos (no reales).
- Próximo paso: integrar datos reales de Google Analytics + clustering de clientes con PyCaret.