# Análisis de Rentabilidad Real — Comercio Omnicanal

Proyecto de análisis de datos para auditar la rentabilidad real de un comercio omnicanal (Mercado Libre, Tiendanube y WhatsApp/Local) durante noviembre de 2026, integrando cuatro fuentes de información: proveedores, ventas, logística y pasarela de pagos.

## Enlaces y recursos del proyecto
* **Base de datos:** [Base De Datos Ecommerce.xlsx](Base%20De%20Datos%20Ecommerce.xlsx)
* **Notebook de limpieza en Google Colab:** [Limpieza Ecommerce.ipynb](Limpieza%20Ecommerce.ipynb)
* **Reporte ejecutivo (PDF):** [Reporte Ejecutivo de Rentabilidad Real](Reporte Ejecutivo de Rentabilidad Real - Noviembre 2026 (ES _ EN).pdf)
* **Tablero interactivo (Looker Studio):** [Ver tablero aquí](PEGA_AQUI_EL_LINK_DE_TU_TABLERO)

## De qué se trata
En la operación diaria, mirar solo el precio de venta frente al costo de reposición o el margen general puede ocultar fugas importantes. Este proyecto parte de datos crudos con inconsistencias reales —precios con distintos formatos de miles y decimales, monedas mezcladas (ARS y USD), formatos de fecha distintos, ventas canceladas o devueltas, números de orden con prefijos, costos de envío atípicos y filas de encabezados o totales en liquidaciones— para limpiarlos, cruzarlos y calcular el **margen neto real** por producto, canal y financiación.

## Impacto y hallazgos clave
* **Detección del "producto trampa":** El **Termo Acero Inoxidable 1L (`SKU-001`)** lidera la facturación mensual (**$2.745.000** en **61 unidades**) y aparenta un **38,00%** de margen bruto, pero su margen neto real cae a **~1,18%** al descontar comisiones de plataforma, financiación en cuotas y envíos bonificados.
* **Identificación de los verdaderos motores de margen:** Productos como **Yerbera Cuero Vacuno** (**35,69%** neto), **Set Matero Completo 4 Piezas** (**33,82%** neto) y **Azucarera Cuero Vacuno** (**31,64%** neto) sostienen la ganancia limpia del negocio.
* **Visibilidad sobre canales y cuotas:** Permite comparar la rentabilidad real entre canales y evaluar el impacto de ofrecer cuotas sin interés o bonificar envíos antes de definir precios, combos o promociones.
