# Inventario E35 — Presentación 2.0

- **Grupo:** 1
- **Fecha:** 25/11/2026
- **Profesor:** Alex Mora
- **Asignatura:** Ingeniería de Requerimientos

## Índice de la presentación original

1. Elicitación Versión 0.1.
2. Requisitos Versión 0.1.
3. Casos de uso Versión 0.2.
4. Modelado de procesos Versión 0.2.

## La empresa

La licorería E35 funciona desde 2024 y comercializa más de 200 productos con su inventario que se registra manualmente, lo que ocasiona omisiones de ventas, pedidos duplicados, desabastecimiento y diferencias en caja.

El proyecto busca comprender el proceso actual y necesidades para desarrollar una plataforma, realizar registros, consultar existencias y generar alertas de productos próximos al agotarse.

![Licorería E35](imagenes/licoreria.png)

## Objetivo y participantes

- Comprender los procesos, necesidades, reglas y restricciones del negocio.
- Administradora: Caterine Parreño; Atención al cliente: María Parreño; y Stakeholder: Alex Mora.
- El equipo distribuye funciones de coordinación, desarrollo, diseño y pruebas.

## Técnicas utilizadas

- Entrevistas semiestructuradas.
- Observación de registros.
- Análisis documental parcial.

La entrevista se planificó en modalidad virtual, de 30 minutos para conocer problemas de inventario, ventas y abastecimiento.

## Necesidades detectadas

Mantener las existencias actualizadas, agilizar el registro de ventas y evitar el doble trabajo. También se necesita definir mínimos de stock, recibir alertas de reposición y mejorar el registro de gastos y el cuadre diario de caja.

## Alcance y restricciones

El proyecto se centra en el control del inventario. Se deben considerar el presupuesto, los equipos disponibles y la experiencia tecnológica del personal.

## Hallazgos y seguimiento

La entrevista permitió conocer el funcionamiento de la licorería E35 y las necesidades de su personal. La información recopilada orientará la definición de los requerimientos de una plataforma para mejorar el control del inventario.

| Aspecto | Hallazgo de la entrevista | Seguimiento propuesto |
| --- | --- | --- |
| Control del inventario | Las existencias se registran manualmente y los conteos se realizan cada 4 o 7 días. | Registrar en el sistema los productos que entran, salen y quedan disponibles. |
| Reposición de productos | Los faltantes se comunican mediante mensajes o llamadas. | Definir cuándo avisar que quedan pocos productos y es necesario comprar más. |
| Registro de ventas | En horas de alta demanda resulta difícil anotar todas las ventas. | Consultar cuánto tiempo debería tomar registrar una venta, incluyendo productos pequeños |
| Abastecimiento | La propietaria realiza los pedidos y recurre a proveedores secundarios ante faltantes urgentes. | Registrar qué se compra, a qué proveedor y cuánto cuesta. |
| Recepción de mercadería | Se revisan los productos contra la factura y se solicitan cambios por botellas rotas. | Definir cómo registrar productos dañados y cambios con el proveedor |
| Caja y gastos | Se necesita un cuadre diario confiable y un registro de gastos. | Decidir qué información de caja y gastos se incluirá en el sistema. |
| Tecnología y reportes | Está pendiente precisar los equipos disponibles y los reportes necesarios. | Revisar los equipos disponibles y preguntar qué reportes necesita la administradora. |

## Requisitos funcionales

| ID | Requisito | Estado |
| --- | --- | --- |
| RF-01 | El sistema deberá permitir al usuario consultar los productos del inventario. | Validado |
| RF-02 | El sistema deberá permitir al administrador registrar un producto nuevo en el inventario (Código, Descripción, Precio, Margen ganancia, Categoría, IVA, Stock mínimo). | Validado |
| RF-03 | El sistema deberá permitir al administrador modificar los datos de un producto. | Validado |
| RF-04 | El sistema deberá permitir al administrador crear categorías y asignar opcionalmente una categoría a cada producto. | Validado |
| RF-05 | El sistema deberá permitir al administrador configurar el umbral de stock mínimo de cada producto de forma individual y recibir una alerta al llegar al mínimo. | Validado |
| RF-06 | El sistema deberá mostrar el reporte de movimientos del inventario en documento XLS y PDF. | Validado |
| RF-07 | El sistema deberá permitir registrar el ingreso de la mercadería entregada por los proveedores. | Validado |
| RF-08 | El sistema deberá permitir registrar una venta y anularla. | Validado |
| RF-09 | El sistema deberá mostrar al usuario las ventas por método de pago. | Validado |
| RF-10 | El sistema deberá permitir registrar gastos que no correspondan a pedidos a proveedores. | Validado |
| RF-11 | El sistema deberá permitir realizar el cierre de caja y generar su reporte cuando sea necesario. | Validado |
| RF-12 | El sistema deberá requerir al usuario el ingreso de sus credenciales (nombre de usuario y contraseña) para iniciar sesión. | Validado |

## Requisitos no funcionales

| ID | Requisito | Estado |
| --- | --- | --- |
| RNF-01 | El sistema deberá estar disponible las 24 horas del día. Se excluyen los mantenimientos programados y avisados al administrador y las fallas de internet. | Validado |
| RNF-02 | El sistema deberá resaltar visualmente en la pantalla de inventario aquellos productos cuyo stock actual sea igual o menor al umbral mínimo establecido. | Validado |
| RNF-03 | El sistema deberá encontrar productos por nombre, código o categoría sin distinguir mayúsculas, minúsculas ni tildes, y admitir coincidencia parcial. | Validado |
| RNF-04 | El sistema deberá mostrar una notificación visual de confirmación al usuario tras el registro exitoso de cualquier transacción o cambio en el sistema. | Validado |
| RNF-05 | El sistema requerirá una conexión a internet estable y fija de manera permanente para operar en línea, debido al alto porcentaje de clientes que pagan mediante transferencias. | Validado |
| RNF-06 | El sistema deberá presentar todos los montos de dinero con el símbolo $ y exactamente dos decimales. | Pendiente |
| RNF-07 | El sistema deberá permitir descargar los reportes de movimientos de inventario en formato PDF y XLS. | Validado |
| RNF-08 | El sistema deberá presentar una pantalla de inicio con un resumen visual que incluya gráficas, avisos y accesos directos antes de mostrar el resto de la información del inventario. | Validado |
| RNF-09 | El sistema deberá procesar las transacciones de venta y las consultas de inventario en menos de 4 segundos. | Pendiente |
| RNF-10 | El sistema deberá asignar la fecha y hora de registro de cada transacción desde el reloj del servidor, sin que el usuario pueda modificarla. | Pendiente |
| RNF-11 | El sistema deberá poder usarse desde los navegadores (Chrome, Edge, Mozilla), en sus dos últimas versiones estables, en computadores de escritorio, portátiles y teléfonos. | Validado |
| RNF-12 | El sistema deberá bloquear valores negativos, letras y decimales inválidos en cantidades de inventario y valores monetarios, y mostrar una ventana emergente de advertencia. | Pendiente |
| RNF-13 | El sistema deberá almacenar las contraseñas cifradas. | Pendiente |
| RNF-14 | El sistema deberá exigir un inicio de sesión individualizado mediante credenciales únicas (nombre de usuario y contraseña) para cada una de las 4 cuentas del sistema (1 cuenta de administrador y 3 cuentas de vendedores). | Validado |
| RNF-15 | El sistema deberá evitar un stock negativo o inconsistente cuando dos usuarios operen sobre el mismo producto al mismo tiempo. | Pendiente |

## Requisitos de negocio

Representan las necesidades principales que debe satisfacer el sistema para beneficiar al negocio.

| ID | Requisito | Estado |
| --- | --- | --- |
| RB-01 | Control del stock en tiempo real mediante un registro digital y alertas de stock mínimo. | Validado |
| RB-02 | Registrar las ventas con múltiples formas de pago y realizar el cierre de caja diario. | Validado |
| RB-03 | Operar el sistema de manera ininterrumpida desde teléfonos móviles y laptops. | Validado |
| RB-04 | Separación de gastos operativos de caja con el control del inventario. | Validado |
| RB-05 | Respaldar la base de datos diariamente. | Validado |

## Reglas de negocio

Son las condiciones y restricciones que el sistema debe respetar según el funcionamiento de la licorería.

| ID | Requisito | Estado |
| --- | --- | --- |
| RN-01 | Prohibir la eliminación definitiva de los productos, solo se permite su desactivación. | Validado |
| RN-02 | Exigir nota de crédito obligatoria para habilitar la devolución del producto. | Validado |
| RN-03 | Prohibir la anulación de facturas a consumidor final. | Validado |
| RN-04 | Registrar insumos del local sin afectar el inventario. | Validado |
| RN-05 | Limitar al rol de vendedor a la facturación y la consulta. | Validado |
| RN-06 | La asignación de la categoría es opcional al registrar un producto. | Validado |
| RN-07 | Exigir una justificación para el registro de bajas por rotura o deterioro. | Validado |

## Roles y permisos del sistema

El sistema contará con cuatro cuentas: una de administrador y tres de vendedores.

| Rol | Cuentas | Permisos |
| --- | --- | --- |
| Administrador | 1 | Gestionar productos; crear categorías; configurar stock mínimo; gestionar ingresos de mercadería; registrar ventas y gastos; realizar cierres de caja; generar reportes. |
| Vendedores | 3 | Iniciar sesión; consultar productos; verificar disponibilidad; realizar facturación; acceder a las funciones autorizadas. |

![Roles y permisos del sistema, lámina original](imagenes/roles_permisos.png)

## Principales módulos del sistema

Se presenta la estructura de los cinco módulos principales del sistema web Inventario E35.

| Módulo | Funciones principales |
| --- | --- |
| Inicio | Panel de información, gráficas, alertas y accesos directos. |
| Administración | Gestión de cuentas, autenticación y permisos. |
| Inventario | Productos, categorías, entradas, bajas, stock mínimo y reportes de movimientos. |
| Ventas | Registro de ventas, facturación, métodos de pago y anulaciones permitidas. |
| Caja | Registro de gastos, cierre de caja y reportes. |

![Estructura de módulos, lámina original](imagenes/modulos.png)

## Matriz de trazabilidad

| ID | Requisito | Problema | Necesidad | Evidencia |
| --- | --- | --- | --- | --- |
| RB-01 | Control del stock en tiempo real mediante un registro digital y alertas de stock mínimo. | Falta de control y actualización del inventario | Controlar el stock en tiempo real y evitar desabastecimientos | No existe un control diario ni un registro digital para revisar faltantes o actualizar el stock al instante |
| RB-02 | Registrar las ventas con múltiples formas de pago y realizar el cierre de caja diario. | Confusiones al registrar ventas y falta de control en caja | Registrar ventas con múltiples pagos y realizar el cierre de caja diario | Dificultades en días de alta afluencia y alto porcentaje de pagos mediante transferencias |
| RB-03 | Operar el sistema de manera ininterrumpida desde teléfonos móviles y laptops. | Limitaciones operativas del registro manual | Acceder al sistema desde teléfonos móviles y laptops | Necesidad de operación continua en el local para agilizar consultas y registros |
| RB-04 | Separación de gastos operativos de caja con el control del inventario. | Mezcla o registro informal de gastos diarios | Separar los gastos operativos de caja del control del inventario | Los gastos se registran de memoria al final del día y se requiere aclarar qué gastos no ingresan al inventario |
| RB-05 | Respaldar la base de datos diariamente. | Riesgo de pérdida o inconsistencia de datos | Proteger la información operativa del negocio | Ausencia de un respaldo digital diario sistematizado en el proceso manual actual |

## Casos de uso más extensos

![Diagramas originales de casos de uso de ventas y reportes](imagenes/casos_uso.png)

### Módulo de ventas

- Actores: Vendedor y Administrador que hereda vendedor.
- Generar factura → incluye Seleccionar cliente y Descontar stock.
- Gestionar contactos → extiende a Crear, Consultar, Actualizar, Deshabilitar.
- Deshabilitar, no borrar → para no perder historial.
- Conexiones: Ventas ↔ Contactos, Ventas ↔ Inventario.

### Módulo de reportes

- Mismos actores, misma herencia.
- 3 reportes: ventas, inventario, compras.
- Include: los tres usan Filtrar por fechas.
- Extend: Exportar (PDF/Excel) es opcional.

## Diagrama de procesos: ventas

![Diagrama original de procesos de ventas, con actividades manuales, asistidas y automáticas](imagenes/proceso_ventas.png)

## Diagrama de procesos: compra de productos

![Diagrama original del proceso de compra de productos, con actividades manuales, asistidas y automáticas](imagenes/proceso_compras.png)

## Conclusiones

El levantamiento de requerimientos permitió identificar las principales dificultades de la licorera E35 donde, partir de esta información se establecieron los requerimientos necesarios para el desarrollo del sistema y posterior validación.

La elaboración de los casos de uso permitió representar los módulos que facilitan la comprensión de las actividades que realizará el personal.

Los diagramas de procesos permitieron representar de manera gráfica para una mejor comprensión por parte de todas las personas involucradas de cómo se desarrollarán los procesos de ventas e inventario.

## Cierre

**Muchas gracias.**
