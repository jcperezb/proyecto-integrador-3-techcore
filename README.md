# Proyecto Integrador Módulo 3 - Dashboard de Ventas TechCore

## Contexto del proyecto

Este proyecto corresponde al Módulo 3 y simula un reto técnico para un rol de **Analista de Datos Junior** en DataVision Analytics. La empresa cliente, **TechCore**, es una cadena de tiendas minoristas especializada en la venta de computadores y accesorios tecnológicos.

El objetivo principal fue transformar una base de datos cruda de ventas en un modelo analítico estructurado, validado y visualizado mediante un dashboard interactivo en Power BI. El proceso incluyó limpieza de datos, modelado relacional, creación de medidas DAX y construcción de visualizaciones orientadas a la toma de decisiones.

---

## Objetivo general

Construir un dashboard interactivo que permita analizar el comportamiento de ventas de TechCore por ciudad, sucursal, marca, fecha, método de pago y características de los clientes.

---

## Herramientas utilizadas

- **Power BI Desktop**: limpieza inicial, transformación de datos, modelo relacional y dashboard interactivo.
- **Power Query**: depuración, normalización y transformación de columnas.
- **Python**: creación del modelo relacional y validaciones de integridad.
- **Pandas**: manipulación y transformación de datos.
- **OpenPyXL**: exportación del modelo a Excel.
- **Excel**: archivo intermedio para importar tablas estructuradas a Power BI.
- **GitHub**: repositorio del proyecto y documentación.

---

## Estructura general del proyecto

```text
Proyecto Integrador M3/
├── Avance_1_Limpieza_Transformacion.pbix
├── ventasTransformed.csv
├── Avance_2_Modelo_Relacional.ipynb
├── modeloVentas.xlsx
├── Avance_3_Dashboard_Interactivo.pbix
└── README.md
```

---

# Avance 1: Limpieza y transformación de datos

## Descripción

En el primer avance se importó la base de datos cruda de ventas en Power BI y se realizó el proceso de limpieza y transformación usando Power Query.

El objetivo fue preparar una base limpia, consistente y lista para ser utilizada en Python durante la construcción del modelo relacional.

## Actividades realizadas

- Importación del archivo original de ventas.
- Revisión general de columnas y tipos de datos.
- Corrección de nombres de columnas para facilitar el trabajo posterior en Python.
- Eliminación de registros duplicados exactos.
- Reemplazo de valores nulos o faltantes.
- Normalización de ciudades.
- Normalización de marcas mediante una tabla auxiliar de equivalencias.
- Validación del cálculo de ventas totales.
- Exportación del archivo limpio como `ventasTransformed.csv`.

## Limpieza de duplicados

Durante la limpieza se identificaron y eliminaron **308 registros duplicados exactos**. Para esto se utilizó la opción de quitar duplicados sobre la tabla completa, conservando una sola versión de cada registro repetido.

## Tratamiento de valores nulos

Se aplicaron reglas diferentes según el tipo de dato:

- En columnas de texto se reemplazaron valores faltantes por `No especificado`.
- En productos faltantes se utilizó `Sin producto`.
- En columnas numéricas como cantidades, precios y subtotales se reemplazaron valores faltantes por `0`.
- En `DescuentoVenta` se reemplazaron valores faltantes por `0`.

## Normalización de marcas

Se creó una tabla auxiliar llamada `TablaMarcas`, que permitió corregir errores de escritura en las columnas de marca de producto.

Ejemplos de correcciones realizadas:

| Marca original | Marca corregida |
|---|---|
| Aple | Apple |
| Lenvo | Lenovo |
| HPP | HP |
| Del | Dell |
| Azus | Asus |
| Acr | Acer |
| Samsng | Samsung |
| Microsofft | Microsoft |
| MSY | MSI |
| Razor | Razer |

Esta tabla se integró mediante la opción **Combinar consultas** en Power Query.

## Validación del total de venta

Durante el proceso se identificó que `DescuentoVenta` no debía tratarse como un valor monetario fijo, sino como una proporción o porcentaje. Por eso, el cálculo correcto del total validado fue:

```text
(SubtotalProducto1 + SubtotalProducto2 + SubtotalProducto3) * (1 - DescuentoVenta)
```

Este ajuste permitió interpretar correctamente el descuento aplicado sobre cada venta.

## Entregables del Avance 1

- `Avance_1_Limpieza_Transformacion.pbix`
- `ventasTransformed.csv`

---

# Avance 2: Construcción del modelo relacional

## Descripción

En el segundo avance se cargó el archivo limpio en Python y se transformó la base plana de ventas en un modelo relacional compuesto por tablas de hechos y dimensiones.

El propósito fue organizar la información de forma más eficiente para facilitar el análisis en Power BI.

## Carga del archivo limpio

El archivo exportado desde Power Query fue cargado en Python usando:

```python
df = pd.read_csv("ventasTransformed.csv", sep=";", encoding="utf-8-sig")
```

Se utilizó `sep=";"` porque el archivo estaba separado por punto y coma, y `encoding="utf-8-sig"` porque permitía conservar correctamente las tildes y eliminar el símbolo especial antes de `VentaID`.

## Tablas creadas

A partir del dataset limpio se crearon las siguientes tablas:

- `Ciudades`
- `Sucursales`
- `Clientes`
- `Vendedores`
- `Productos`
- `Facturas`
- `DetalleFacturas`

## Modelo relacional

El modelo quedó organizado de la siguiente forma:

```text
Ciudades 1 → * Sucursales
Sucursales 1 → * Facturas
Clientes 1 → * Facturas
Vendedores 1 → * Facturas
Facturas 1 → * DetalleFacturas
Productos 1 → * DetalleFacturas
```

## Descripción de las tablas principales

### Ciudades

Contiene las ciudades donde se encuentran las sucursales.

Columnas principales:

- `CiudadID`
- `NombreCiudad`

### Sucursales

Contiene la información de las sucursales y su ciudad correspondiente.

Columnas principales:

- `SucursalID`
- `SucursalNombre`
- `CiudadID`

### Clientes

Contiene la información de los clientes.

Columnas principales:

- `ClienteID`
- `ClienteNombre`
- `GeneroCliente`
- `Edadcliente`
- `CorreoCliente`
- `TelefonoCliente`
- `DireccionCliente`

### Vendedores

Contiene el listado de vendedores.

Columnas principales:

- `VendedorID`
- `VendedorNombre`

### Productos

Contiene los productos vendidos, junto con su marca y precio.

Columnas principales:

- `ProductoID`
- `Nombre`
- `Marca`
- `Precio`

### Facturas

Contiene la información general de cada venta o factura.

Columnas principales:

- `FacturaID`
- `FechaVenta`
- `HoraVenta`
- `SucursalID`
- `ClienteID`
- `VendedorID`
- `MetodoPago`
- `DescuentoVenta`
- `TotalVenta`

### DetalleFacturas

Contiene el detalle de los productos vendidos en cada factura.

Columnas principales:

- `DetalleID`
- `FacturaID`
- `ProductoID`
- `Cantidad`
- `Precio`
- `Subtotal`
- `Descuento`

## Transformación a formato largo

La base original tenía hasta tres productos por venta en columnas separadas:

- `Producto1`
- `Producto2`
- `Producto3`

En Python, estas columnas se transformaron a formato largo para construir la tabla `DetalleFacturas`. Esto permitió tener una fila por cada producto vendido y facilitó el análisis por producto, marca y cantidad.

## Validación de integridad referencial

Se realizaron validaciones para confirmar que las claves foráneas existieran correctamente en sus tablas relacionadas.

Validaciones realizadas:

- `FacturaID` en `DetalleFacturas` existe en `Facturas`.
- `ProductoID` en `DetalleFacturas` existe en `Productos`.
- `ClienteID` en `Facturas` existe en `Clientes`.
- `SucursalID` en `Facturas` existe en `Sucursales`.
- `VendedorID` en `Facturas` existe en `Vendedores`.
- `CiudadID` en `Sucursales` existe en `Ciudades`.

## Ajuste de FacturaID

Durante la construcción del modelo en Power BI se detectó que `FacturaID` tenía duplicados en la tabla `Facturas`, lo que generaba una relación muchos a muchos con `DetalleFacturas`.

Para corregirlo, se ajustó la tabla `Facturas` en Python, dejando una sola fila por `FacturaID`. Esto permitió establecer una relación correcta de uno a muchos:

```text
Facturas[FacturaID] 1 → * DetalleFacturas[FacturaID]
```

## Reportes rápidos generados en Python

También se generaron reportes rápidos para validar el comportamiento general de las ventas:

- Total de ventas por marca.
- Top 10 productos más vendidos.

## Exportación del modelo

Todas las tablas fueron exportadas a un archivo Excel llamado:

```text
modeloVentas.xlsx
```

Este archivo fue usado posteriormente como fuente principal en Power BI.

## Entregables del Avance 2

- `Avance_2_Modelo_Relacional.ipynb`
- `modeloVentas.xlsx`

---

# Avance 3: Dashboard interactivo en Power BI

## Descripción

En el tercer avance se importó el archivo `modeloVentas.xlsx` en Power BI para construir el modelo relacional, crear medidas DAX y diseñar un dashboard interactivo.

El dashboard permite analizar las ventas de TechCore desde diferentes dimensiones, como ciudad, marca, método de pago, fecha y edad de los clientes.

## Tablas importadas en Power BI

Se importaron las siguientes tablas principales:

- `Ciudades`
- `Sucursales`
- `Clientes`
- `Vendedores`
- `Productos`
- `Facturas`
- `DetalleFacturas`

Las tablas auxiliares de validación y reportes rápidos no se usaron como parte principal del modelo analítico.

## Relaciones creadas en Power BI

Las relaciones configuradas fueron:

```text
Ciudades[CiudadID] 1 → * Sucursales[CiudadID]
Sucursales[SucursalID] 1 → * Facturas[SucursalID]
Clientes[ClienteID] 1 → * Facturas[ClienteID]
Vendedores[VendedorID] 1 → * Facturas[VendedorID]
Facturas[FacturaID] 1 → * DetalleFacturas[FacturaID]
Productos[ProductoID] 1 → * DetalleFacturas[ProductoID]
```

## Tipos de datos revisados en Power BI

Se revisaron los tipos de datos para evitar errores en relaciones y visualizaciones:

- `FacturaID`: Texto.
- IDs internos como `ClienteID`, `SucursalID`, `ProductoID`, `CiudadID` y `VendedorID`: Número entero.
- Columnas monetarias como `Precio`, `Subtotal`, `TotalVenta` y `VentasTotales`: Número decimal.
- `DescuentoVenta` y `Descuento`: Número decimal.
- `FechaVenta`: Fecha.
- `HoraVenta`: Hora.
- Nombres, marcas, ciudades, métodos de pago, correos y teléfonos: Texto.

## Medidas DAX creadas

Se crearon las siguientes medidas principales:

```DAX
VentasTotales = SUM(DetalleFacturas[Subtotal])
```

```DAX
ProductosVendidos = SUM(DetalleFacturas[Cantidad])
```

```DAX
CantidadFacturas = DISTINCTCOUNT(Facturas[FacturaID])
```

```DAX
TicketPromedio = DIVIDE([VentasTotales], [CantidadFacturas])
```

```DAX
MargenVentas = [VentasTotales] * 0.30
```

```DAX
ParticipacionCiudad =
DIVIDE(
    [VentasTotales],
    CALCULATE([VentasTotales], ALL(Ciudades))
)
```

La medida de margen se calculó como una estimación del 30% porque la base no incluía costos unitarios.

## Visualizaciones creadas

El dashboard incluye las siguientes visualizaciones:

### Tarjetas KPI

Se crearon tarjetas para mostrar:

- Ventas totales.
- Ticket promedio.
- Productos vendidos.
- Cantidad de facturas.

### Evolución de ventas

Se creó un gráfico de línea para analizar la evolución de las ventas por fecha, año y mes.

### Ventas por marca

Se creó un gráfico de barras para comparar el desempeño de ventas por marca.

### Ventas por ciudad

Se creó una visualización geográfica o alternativa por ciudad para analizar la distribución territorial de las ventas.

### Segmentadores interactivos

Se agregaron segmentadores para permitir el análisis dinámico por:

- Ciudad.
- Marca.
- Método de pago.
- Rango de fechas.
- Rango de edad.

## Jerarquías utilizadas

Se trabajaron jerarquías para facilitar la navegación en el dashboard:

```text
Fecha → Año → Mes → Día
```

```text
Ciudad → Sucursal
```

Estas jerarquías permiten analizar la información desde niveles generales hasta niveles más detallados.

## Observaciones durante el desarrollo

Durante el desarrollo del dashboard se presentaron algunos ajustes técnicos importantes:

- Al actualizar el modelo, algunas medidas DAX tuvieron que recrearse.
- Se revisaron los tipos de datos en Power Query para corregir errores en visualizaciones.
- La columna `FechaVenta` fue revisada porque inicialmente se interpretó como número serial de Excel.
- Se verificó que `FacturaID` tuviera el mismo tipo de dato en `Facturas` y `DetalleFacturas`.
- Se identificó que la ciudad de Cali presentaba un comportamiento diferente en algunos filtros, posiblemente por la cantidad limitada de sucursales y registros asociados. Se decidió conservar el modelo y priorizar la funcionalidad general del dashboard.

## Conclusiones estratégicas

El dashboard permite identificar el comportamiento de las ventas por ciudad, marca, método de pago y rango de edad. Esto facilita el análisis de segmentos específicos y permite comparar el desempeño comercial entre distintas ubicaciones y categorías de producto.

A partir de las visualizaciones se pueden observar marcas con mayor participación en ventas, lo que puede apoyar decisiones de inventario, campañas comerciales y priorización de productos. Además, los filtros interactivos permiten analizar subconjuntos específicos de clientes y periodos de tiempo, haciendo que el reporte sea útil para diferentes necesidades de negocio.

El modelo relacional construido permite organizar la información de manera más clara y escalable que una tabla plana, facilitando el análisis posterior en Power BI.

---

## Entregables finales

- `Avance_1_Limpieza_Transformacion.pbix`
- `ventasTransformed.csv`
- `Avance_2_Modelo_Relacional.ipynb`
- `modeloVentas.xlsx`
- `Avance_3_Dashboard_Interactivo.pbix`
- `README.md`

---

## Autora

Proyecto desarrollado como parte del Módulo 3, con el objetivo de practicar limpieza de datos, modelado relacional, análisis visual e interpretación estratégica de información comercial.
