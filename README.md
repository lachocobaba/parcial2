# parcial2

# SISTEMA DE ALQUILER DE VEHÍCULOS

## 1. Datos del Estudiante y Asignatura

- **Nombre:** Abel Martin Robles
- **Matrícula:** 2025-1659
- **Asignatura:** Programación Básica
- **Evaluación:** Segundo Parcial
- **Profesor:** Gamalier Reyes del Carmen

---

## 2. Descripción del Programa

Aplicación de escritorio desarrollada en **C# (Windows Forms)** que permite gestionar y calcular cotizaciones para el alquiler de vehículos.

El sistema permite registrar múltiples vehículos en una misma orden, aplicar cargos por coberturas y accesorios opcionales, gestionar descuentos para clientes corporativos, calcular costos de entrega a domicilio y desglosar el impuesto correspondiente (ITBIS).

Su objetivo principal es facilitar el proceso de cotización de alquileres, automatizando los cálculos y mostrando al usuario un resumen detallado de los costos.

---

## 3. Datos de Entrada

Para operar el sistema, el usuario debe ingresar los siguientes datos a través de la interfaz gráfica:

### Datos del Cliente y la Orden

- **Nombre del cliente:** Texto ingresado en `txtCliente`.
- **Fecha de salida:** Fecha seleccionada en `dtpSalida`.
- **Tipo de cliente:** Selección de cliente corporativo mediante la casilla `chkCorporativo`.
- **Tipo de entrega:** Selección entre entrega en sucursal (`rbtSucursal`) o entrega a domicilio (`rbtDomicilio`).

### Datos del Vehículo (por cada registro)

- **Descripción del vehículo:** Nombre o modelo ingresado en `txtVehiculo`.
- **Tarifa diaria:** Monto numérico base ingresado en `txtTarifa`.
- **Cantidad de días:** Valor numérico entre 1 y 30 seleccionado en `nudDias`.
- **Tipo de cobertura:** Selección entre seguro básico (`rbtBasico`) o seguro completo (`rbtCompleto`).
- **Servicio adicional:** Selección opcional de GPS mediante `chkGps`.

---

## 4. Proceso

El programa ejecuta las siguientes validaciones y cálculos matemáticos:

### 4.1 Validación de Campos

Verifica que el nombre del vehículo no esté vacío, que la tarifa diaria sea un número válido y que exista al menos un vehículo en la lista antes de calcular el total.

### 4.2 Cálculo de Tarifa Diaria Ajustada

- Si se selecciona **Seguro Completo**, se suman **RD$ 300.00** a la tarifa diaria.
- Si se selecciona **GPS**, se suman **RD$ 100.00** a la tarifa diaria.

### 4.3 Cálculo por Línea y Subtotal

- **Importe de Línea:** Tarifa Diaria Ajustada × Cantidad de Días.
- **Subtotal:** Sumatoria de todos los importes agregados a la lista.

### 4.4 Cálculo de Descuentos, Cargos e Impuestos

- **Descuento Corporativo:** Si está marcado, se calcula el **15%** sobre el subtotal (`Subtotal × 0.15`).
- **Cargo a Domicilio:** Si se elige entrega a domicilio, se suman **RD$ 500.00**; en sucursal es **RD$ 0.00**.
- **Monto Gravable:** `(Subtotal - Descuento) + Cargo a Domicilio`.
- **ITBIS (18%):** `Monto Gravable × 0.18`.
- **Total General:** `Monto Gravable + ITBIS`.

---

## 5. Salida

El sistema muestra los resultados en pantalla mediante los siguientes controles:

### 5.1 Listado Detallado

**`lstAlquileres`:** Muestra cada vehículo agregado con formato tabular alineado, incluyendo:

- Cantidad de días.
- Descripción del vehículo con sus extras.
- Tarifa diaria ajustada.
- Importe total de la línea.

### 5.2 Resumen Financiero

Las etiquetas de texto muestran los resultados en formato de moneda dominicana (`RD$`):

- **Subtotal (`lblSubtotal`):** Suma acumulada de los vehículos.
- **Descuentos (`lblDescuentos`):** Monto descontado si es cliente corporativo.
- **Domicilio (`lblDomicilio`):** Cargo aplicado por envío.
- **ITBIS (`lblItbis`):** Impuesto calculado del 18%.
- **Total General (`lblTotal`):** Monto final a pagar por el cliente.

---

## 6. Conclusión

El desarrollo de este sistema de alquiler de vehículos permite poner en práctica los conocimientos adquiridos en la asignatura de Programación Básica, utilizando el lenguaje C# y el entorno Windows Forms.

Mediante esta aplicación se aplican conceptos fundamentales de programación, como variables, estructuras condicionales, validaciones, operaciones matemáticas, eventos y manejo de controles gráficos.

Además, el programa facilita la gestión de cotizaciones al automatizar el cálculo de tarifas, seguros, servicios adicionales, descuentos, cargos de entrega e impuestos, ofreciendo un resultado organizado y fácil de interpretar para el usuario.

<img width="1248" height="700" alt="image" src="https://github.com/user-attachments/assets/92eb42cb-9173-421d-b9e5-f2d450d6bc68" />

<img width="1677" height="938" alt="image" src="https://github.com/user-attachments/assets/0a8e31bc-8895-4531-b040-acce90bedfb3" />
