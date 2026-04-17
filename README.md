# Instacart-Analisis-De-Datos

## Descripción del Proyecto

Este proyecto consiste en el análisis de datos de **Instacart**, una plataforma de entregas de supermercado en línea. El objetivo principal fue limpiar, transformar y analizar los datos para descubrir patrones de compra, frecuencia de pedidos y comportamiento de los clientes.

Se trabajó con múltiples tablas relacionadas, simulando una base de datos comercial real.

---

## Objetivos

- Limpiar y preparar datos reales para análisis.
- Detectar patrones de compra de los usuarios.
- Identificar horarios y días con mayor actividad.
- Encontrar los productos más populares.
- Analizar recompra y fidelidad de clientes.
- Practicar análisis exploratorio de datos con Python y pandas.

---

## Dataset Utilizado

El proyecto utiliza cinco archivos CSV:

- `instacart_orders.csv` → Información general de pedidos.
- `products.csv` → Catálogo de productos.
- `aisles.csv` → Categorías o pasillos.
- `departments.csv` → Departamentos generales.
- `order_products.csv` → Productos incluidos en cada pedido.

---

## Limpieza y Preparación de Datos

### Correcciones realizadas

- Lectura correcta de archivos usando separador `;`.
- Conversión de tipos de datos.
- Validación de columnas numéricas e identificadores.
- Revisión de estructuras entre tablas relacionadas.

### Valores ausentes detectados

#### `days_since_prior_order`

Los valores nulos representan el primer pedido de un usuario, por lo tanto son coherentes con la lógica del negocio.

#### `product_name`

Se encontraron nombres faltantes posiblemente por:

- errores de carga,
- productos descontinuados,
- registros incompletos.

### Duplicados encontrados

#### Tabla orders

Se detectaron **15 filas duplicadas exactas**, las cuales fueron eliminadas.

#### Tabla products

Se encontraron nombres repetidos por diferencias de mayúsculas/minúsculas.

---

## Análisis Exploratorio de Datos

### Horario de pedidos

Los pedidos se concentran principalmente entre:

- 10 AM y 4 PM

Existe poca actividad durante madrugada.

### Días con más pedidos

Los días más activos fueron:

- Domingo
- Lunes

### Tiempo hasta siguiente pedido

Se observaron picos frecuentes en:

- 7 días
- 14 días
- 30 días

Esto sugiere hábitos de compra recurrentes.

---

## Productos Más Populares

El producto con mayor frecuencia de compra fue:

- **Banana**

También destacó como:

- producto más recomprado,
- producto agregado primero al carrito con mayor frecuencia.

---

## Recompra y Fidelidad

Se detectaron distintos perfiles de clientes:

- Usuarios que casi no repiten productos.
- Usuarios con recompra moderada.
- Usuarios altamente fieles a ciertos artículos.

Además, algunos productos tienen altas tasas de recompra aunque no sean los más vendidos.

---

## Principales Conclusiones

### 1. Patrón horario claro

La mayoría de compras ocurre durante el día.

### 2. Clientes recurrentes

Muchos usuarios compran semanal o mensualmente.

### 3. Dominio de productos frescos

Las frutas, especialmente banana, lideran el consumo.

### 4. Alta fidelidad en ciertos productos

Algunos artículos generan hábitos fuertes de recompra.

### 5. Valor comercial del análisis

Estos hallazgos pueden utilizarse para:

- recomendaciones personalizadas,
- optimización de inventario,
- promociones estratégicas,
- segmentación de clientes,
- predicción de recompra.

---


## Autor

Proyecto desarrollado como práctica integral de análisis de datos enfocado en limpieza, exploración e interpretación de comportamiento del consumidor.