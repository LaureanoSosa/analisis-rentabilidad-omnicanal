# Análisis de Rentabilidad Real — Comercio Omnicanal

Proyecto de análisis de datos para auditar la rentabilidad real de un comercio omnicanal (Mercado Libre, Tiendanube y WhatsApp/Local) durante un mes de operación (noviembre de 2026), integrando cuatro fuentes desconectadas: proveedores, ventas, logística y pasarela de pagos[cite: 4, 5].

## Enlaces y recursos del proyecto
* **Datos de entrada y script generador:** [`data/`](data/) (`lista_proveedores.csv`, `ventas_canales.csv`, `logistica_envios.csv`, `resumen_pasarela_pagos.csv` y `generar_datos.py`)[cite: 4]
* **Notebook de limpieza y cruce en Google Colab:** [`notebook/limpieza_ventas.ipynb`](notebook/limpieza_ventas.ipynb)[cite: 1, 8]
* **Reporte ejecutivo (PDF):** [`reports/reporte_rentabilidad_nov_2026.pdf`](reports/reporte_rentabilidad_nov_2026.pdf)[cite: 5]
* **Tablero interactivo (Looker Studio):** [Ver tablero aquí](PEGA_AQUI_EL_LINK_DE_TU_TABLERO)[cite: 1, 6, 8]

## De qué se trata
En la operación diaria, mirar solo el precio de venta frente al costo de reposición o el margen general puede ocultar fugas importantes[cite: 4, 5, 6]. Este proyecto toma datos crudos con inconsistencias reales —duplicados de precios, monedas mezcladas (ARS y USD), formatos de fecha distintos, ventas canceladas/devueltas, números de orden con prefijos, costos de envío atípicos y filas de totales/encabezados en liquidaciones— para limpiarlos, unificarlos y calcular el **margen neto real** por producto, canal y financiación[cite: 1, 2, 4, 8].

## Impacto y hallazgos clave
* **Detección del "producto trampa":** El **Termo Acero Inoxidable 1L (`SKU-001`)** lidera la facturación mensual (**$2.745.000** en **61 unidades**) y aparenta un **38,00%** de margen bruto, pero su margen neto real cae a **~1,18%** al sumar comisiones de marketplace, financiación en cuotas y envíos bonificados[cite: 2, 4, 5].
* **Identificación de los verdaderos motores de margen:** Productos como **Yerbera Cuero Vacuno** (**35,69%** neto), **Set Matero Completo 4 Piezas** (**33,82%** neto) y **Azucarera Cuero Vacuno** (**31,64%** neto) sostienen la ganancia limpia del negocio[cite: 4, 5].
* **Visibilidad sobre canales y cuotas:** Permite comparar la retención de margen entre canales y ver el impacto financiero de ofrecer 6 cuotas sin interés frente a pagos de contado o canales directos, orientando decisiones de precios, combos y promoción[cite: 5, 8].
