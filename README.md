# RetailPro | Proyecto de análisis de datos

Proyecto de análisis de ventas de RetailPro. El repositorio reúne consultas SQL, el flujo de preparación y el modelo de análisis desarrollado en Power BI.

## Herramientas

- **SQL Server:** consultas de negocio y consultas con relaciones entre tablas.
- **Power BI Desktop:** preparación de datos con Power Query, modelo relacional y medidas DAX.

## Estructura del repositorio

- `modulo_3/ventas_tech_db.sql`: creación y carga de la base de datos de práctica.
- `Modulo_4/m4_consultas_negocio.sql`: resumen mensual, ranking de productos y otras consultas de negocio.
- `Modulo_5/m5_consultas_joins.sql`: consultas con INNER JOIN y LEFT JOIN.
- `Modulo_6/`: archivo de Power BI y evidencias del proceso ETL.
- `Modulo_8/Grosso_Leandro_Checkpoint2.pbix`: modelo de datos y medidas DAX del Checkpoint 2.

## Cómo ejecutar las consultas SQL

1. Abrí SQL Server Management Studio (SSMS) y conectate a una instancia de SQL Server.
2. Si todavía no existe, ejecutá primero `modulo_3/ventas_tech_db.sql` para crear y cargar la base de datos de práctica.
3. Abrí `Modulo_4/m4_consultas_negocio.sql` o `Modulo_5/m5_consultas_joins.sql` en SSMS.
4. Ejecutá cada consulta y revisá sus resultados. Los scripts usan la base `Ventas_Tech_DB`; no crean la base por sí solos.

## Archivos de Power BI

Abrí el archivo `.pbix` correspondiente con Power BI Desktop para consultar el proceso ETL, las relaciones del modelo y las visualizaciones o medidas incluidas en cada entrega.
