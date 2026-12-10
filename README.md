# Análisis de Rentabilidad Real — Comercio Omnicanal

Proyecto de análisis de datos para auditar la rentabilidad real de un comercio omnicanal (Mercado Libre, Tiendanube y WhatsApp/Local) durante noviembre de 2026, integrando cuatro fuentes de información: proveedores, ventas, logística y pasarela de pagos.

## Enlaces y recursos del proyecto
* **Base de datos:** [Base De Datos Ecommerce.xlsx](Base%20De%20Datos%20Ecommerce.xlsx)
* **Notebook de limpieza en Google Colab:** [Limpieza Ecommerce.ipynb](Limpieza%20Ecommerce.ipynb)
* **Reporte ejecutivo bilingüe (PDF):** [Reporte Ejecutivo de Rentabilidad Real - Noviembre 2026 (ES _ EN).pdf](Reporte%20Ejecutivo%20de%20Rentabilidad%20Real%20-%20Noviembre%202026%20(ES%20_%20EN).pdf)
* **Tablero interactivo (Looker Studio):** [Ver tablero aquí](https://datastudio.google.com/reporting/14d717e6-e27a-4f38-8400-f861fedd94c1)

## De qué se trata
En la operación diaria, mirar solo el precio de venta frente al costo de reposición o el margen general puede ocultar fugas importantes. Este proyecto parte de datos crudos con inconsistencias reales —precios con distintos formatos de miles y decimales, escalas alteradas, monedas mezcladas (ARS y USD), formatos de fecha distintos, ventas canceladas o devueltas, números de orden con prefijos, costos de envío atípicos y filas de encabezados o totales en liquidaciones— para limpiarlos, cruzarlos y calcular el **margen neto real** por producto, canal y financiación.

## Impacto y hallazgos clave
* **Ajuste de costos y margen neto real:** Tras corregir los costos de reposición de la mercadería en la limpieza, el negocio muestra **$8.247.500** en facturación válida (180 órdenes), **$3.287.610** de ganancia bruta (**39,9%**), **$1.788.040** en costos operativos ocultos (**21,7%** sobre ventas) y **$1.499.570** de ganancia neta (**18,2%** de margen neto real).
* **Detección del "producto trampa":** El **Termo Acero Inoxidable 1L (`SKU-001`)** lidera la facturación mensual (**$2.745.000** en **61 unidades**) y aparenta un **38,00%** de margen bruto, pero su margen neto real cae a **1,18%** por comisiones de plataforma, cuotas sin interés y envíos bonificados.
* **Motores de ganancia y decisiones comerciales:** Permite distinguir los productos con mayor margen neto real (como **Yerbera Cuero Vacuno** con **35,69%** o **Set Matero Completo 4 Piezas** con **33,82%**) y evaluar el impacto de canales y cuotas antes de definir precios, combos o promociones.
