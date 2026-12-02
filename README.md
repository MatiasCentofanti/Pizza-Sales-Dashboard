# Pizza Sales Dashboard

Dashboard de ventas de una pizzería sobre un dataset público de un año completo (2015): unas 21.350 órdenes y 96 variantes de pizza en 4 categorías. Modelo en SQL Server y reporte en Power BI.

**En una línea:** ingresos por $817.860 con un ticket promedio estable de $38,31; el viernes vende casi 40% más que el domingo.

![Dashboard de Pizza Sales](pizza_dashboard_background.png)

## Qué encontré

- **Ticket promedio de $38,31**, más estable mes a mes de lo esperado.
- **El domingo es el día más flojo** ($99 mil) y el viernes el pico ($136 mil): casi 40% de diferencia.
- **Classic lidera en ingresos**, pero por muy poco margen sobre Supreme.

## Qué muestra el dashboard

- Ingresos, órdenes, pizzas vendidas y ticket promedio, filtrables por categoría, tamaño y fecha
- Evolución mensual de ingresos con variación contra el mes anterior
- Ingresos por categoría (Classic, Supreme, Chicken, Veggie)
- Top 5 pizzas por ingresos
- Ventas por día de la semana

## Cómo lo hice

- **SQL Server / T-SQL:** modelo de 4 tablas normalizadas (pizza_types, pizzas, orders, order_details) con relaciones por clave foránea, y consultas de validación.
- **Power BI + DAX:** modelo semántico, tabla calendario y medidas.
- **PowerPoint:** diseño del fondo del reporte.
- Validé cada consulta y cada medida DAX contra los CSV originales, usando IA como copiloto en el proceso.

## Stack y contenido

`SQL Server` · `T-SQL` · `Power BI` · `DAX`

- `01_pizza_sales_schema_and_load.sql`: creación de tablas y carga de datos
- `02_pizza_sales_analysis_queries.sql`: consultas de validación y exploración
- `Pizza_Sales_Dashboard.pbix`: reporte de Power BI

Dataset público "Pizza Place Sales" (los CSV no están incluidos en el repositorio).
