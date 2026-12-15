# Presentación de Inventario E35

- **Grupo:** 1
- **Fecha:** 21-10-2026
- **Profesor:** Alex Mora
- **Asignatura:** Ingeniería de Requerimientos

## Índice

1. Situación actual del problema.
2. Reglas, excepciones y restricciones.
3. Evidencias y problemas.
4. Necesidades y pre-requisitos.
5. Plan de acción.
6. Resultados esperados.

## 1. Situación actual del problema

- Falta de un sistema automatizado de inventario.
- Errores en el registro de ventas y caja.
- Descoordinación en el abastecimiento de productos.
- Duplicación de tareas y pérdida de tiempo.
- Dificultades para planificar el inventario en temporadas de alta demanda.

### Contexto

La licorería presenta dificultades en la gestión y el control de sus procesos comerciales debido a que el registro de ventas, entradas y salidas de mercadería se realiza manualmente mediante hojas de papel.

El control del inventario se realiza de manera irregular, generalmente cada cuatro a siete días, debido al tiempo que requiere contabilizar manualmente cada producto y a la atención continua de los clientes.

El registro de las ventas y los movimientos de caja uando aumenta la afluencia de clientes, el personal tiene dificultades para anotar todas las transacciones.

La manera en que se lleva la información genera duplicación de tareas, debido a que el personal debe registrar las ventas y actualizar por separado los movimientos del inventario.

En general, el manejo manual y disperso de la información comercial, las inconsistencias en los registros de ventas y caja, la actualización poco frecuente del inventario y las dificultades para coordinar el abastecimiento de mercadería.

## 2. Reglas, excepciones y restricciones: Inventario E35

### Reglas

- **Horario de atención:** Cumplir obligatoriamente con el horario de atención de lunes a domingo desde las 14:00 pm hasta la 01:00 am.
- **Sello de seguridad:** Todo licor embotellado debe contar obligatoriamente con su sello de seguridad visible.
- **Gestión de compras:** La propietaria es la encargada de decidir qué licores comprar, realizar los pedidos a los proveedores, definir la cantidad de cada licor a adquirir y gestionar el inventario según las temporadas.

### Excepciones

- **Descuadres en caja:** Cuando falta o sobra dinero en la caja el personal termina intentando recordar o adivinar qué ocurrió.
- **Agotamiento imprevisto:** Si un producto de alta demanda se agota sin tiempo para el pedido normal, se recurre a un proveedor secundario más costoso.
- **Botellas rotas:** Si un proveedor entrega botellas rotas, la encargada de ventas realiza la verificación al momento de la entrega con la factura.

### Restricciones

- **Dificultad en el registro por alta afluencia:** Durante la mayor afluencia de clientes se complica anotar cada venta en papel.
- **Variación del patrón de consumo y presupuesto:** En temporadas de alta demanda aumenta significativamente la venta de whiskies y champán, lo que requiere aumentar el stock.

## 3. Evidencias y problemas

El proyecto Inventario E35 surge de la necesidad de mejorar el control de productos en la licorería E35. Mediante el análisis de la situación actual y una entrevista con las responsables del negocio, se identificaron dificultades en el registro de inventario, el abastecimiento y el control de ventas.

### Evidencias

- **Registros físicos:** Se observó que se utiliza una hoja para la entrada y salida de procutos.
- **Inventario periódico:** Los conteos se realizan cada cuatro o siete días y frecuentemente quedan incompletos ya que es confuso y demorado.
- **Ventas no registradas:** Durante las horas de mayor afluencia se omiten algunas transacciones por la alta demanda de clientes.
- **Falta de control de existencias:** Se identificaron pedidos duplicados y agotamiento inesperado de productos que no fueron comprados anteriormente.
- **Compras de emergencia:** Se recurre a proveedores secundarios con precios más elevados cuando faltan productos.

### Problemas identificados

1. **Registro manual:** Dificultad para mantener actualizadas las entradas, salidas y cantidades disponibles de los productos.
2. **Desabasecimiento:** Agotamiento de productos por falta de control del stock.
3. **Pedidos duplicados:** Compra de productos que todavía se encuentran disponibles en el negocio.
4. **Descuadres de caja:** Diferencias por ventas, gastos y transferencias que no se registran oportunamente.

## 4. Necesidades y pre-requisitos

| Código de Necesidad | Necesidades | Código de Pre-requerimiento | Pre-requerimientos |
| --- | --- | --- | --- |
| N01 | Un inventario actualizado de los productos. | RF01 | Un sistema que cuente con un inventario digitalizado de los productos. |
| N02 | Identificar los productos faltantes. | RF02 | El sistema notifica cuando el stock es mínimo de un producto para anticipar la escasez de un producto. |
| N03 | Mejor gestión y control de la mercadería. | RF03 | El sistema debe organizar los productos por categoría para un mejor control de inventario. |
| N04 | Revisión constante de productos disponibles. | RF04 | El personal se encarga de guardar los datos para verificar el abastecimiento diario. |
| N05 | Reducir el tiempo de registro de ventas. | RF05 | El sistema contará con un acceso para el registro de nuevos productos. |
| N06 | Mejorar la gestión de venta y registro de productos pequeños. | RF06 | El personal debe registrar los productos vendidos, todos con igual importancia. |
| N07 | Registrar los gastos del día sin depender de la memoria. | RF07 | El sistema contará con un módulo de gastos que descuente automáticamente de la caja del día. |
| N08 | Saber que producto rota más. | RF08 | El sistema generara reportes de rotación y ventas por producto, categoría y periodo |
| N09 | Disponer de una actualización automática del stock. | RF09 | El sistema debe actualizar de manera dinámica la entrada y salida del stock. |
| N10 | Mejorar el control de la mercadería que los proveedores entregan. | RF10 | El sistema deberá permitir la entrada de mercadería y la actualizando las cantidades disponibles. |

## 5. Plan de acción

### Planificación de la elicitación

- Se define el proyecto "Inventario E35" enfocado en resolver el control manual y desabastecimiento de la licorería.
- Se establecen los roles de los integrantes: Gabriel (Scrum Master), Naomi (Tester/Product Owner), Katherine (Backend), Paula (Frontend), Misael (Full Stack) y Doménica (Diseñadora UX/UI).

### Preparación y ejecución de la entrevista

- Se programó la entrevista de forma virtual con los stakeholders Caterine y María Parreño.
- Se asignaron responsabilidades específicas al equipo para dirigir, tomar notas, controlar el tiempo y observar temas pendientes durante la sesión.

### Análisis posterior y requerimientos

- Se definieron los problemas y las necesidades de los usuarios.
- Se tradujeron los hallazgos en requerimientos funcionales preliminares orientados al sistema digital.

## 6. Resultados esperados: Inventario E35

- Consulta del stock real en cualquier momento.
- Aviso al bajar del mínimo (ej. 12 aguas).
- Productos organizados por categoría.
- Pedidos mejor planificados.
- Sin pedidos duplicados ni compras de emergencia.
- Cada venta se registra una vez y descuenta stock.
- Ingreso de mercadería.
- Conteos y visualización de productos.

### Impacto en la licorería E35

| Caja confiable | Decisiones con datos | Temporada alta |
| --- | --- | --- |
| El cuadre diario coincide con ventas, transferencias y gastos. | Reportes de rotación por producto y por periodo. | Historial para preparar Finados, Navidad y fin de año. |

**De hojas manuales e informales a un inventario en tiempo real. Menos quiebres de stock y menos ventas perdidas.**

## Cierre

**Muchas gracias.**

> **Nota de conversión:** La diapositiva final también contiene estos textos de plantilla: `www.sitioincreible.com`, `10.2030`, `LICEO SANTA MARÍA` y `MACARENA FERRERO`. Se conservan aquí para revisión; no se atribuyen al proyecto E35. Esta versión convierte el contenido textual en un documento editable; no reproduce las fotografías ni la decoración de las diapositivas.
