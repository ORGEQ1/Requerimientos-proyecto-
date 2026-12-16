# EquipoN1_Documento_Requisitos_v0.2

> Convertido desde PDF mediante extracción de texto.

## Página 1

DOCUMENTO DE REQUISITOS v0.2


Asignatura
Ingeniería de Requerimientos
Proyecto
Inventario E35 – Licorería E35 (Riobamba, Ecuador)
Equipo
Equipo N° 1
Integrantes
Gabriel Guambo – SCRUM Master
Naomi Vallejo – Tester / Product Owner
Katherine Santamaria – Backend
Paula Camacho – Frontend
Misael Quishpe – Full Stack
Doménica Viscarra – Diseñadora UX/UI
Alex Mora – Stakeholder
Stakeholder principal
Caterine Parreño / Administradora del negocio
Documento base
Documento de Requisitos v0.1
Versión
0.2
Fecha
03/11/2026
Estado
Validación parcial (Entrevista 2)

## Página 2

1. Control de versiones

Versión
Fecha
Responsable
Descripción
0.1
16/10/2026
Equipo N° 1
Levantamiento inicial tras la Entrevista 1 (planificación y diagnóstico del
proceso manual).
0.2
03/11/2026
Equipo N° 1
Actualización con los resultados de la Entrevista 2 (validación de
requisitos con Caterine Parreño). Se incorporan reglas de inventario,
ventas, gastos, cierre de caja y restricciones técnicas.

2. Relación con el Project Charter
2.1 Propósito
Este documento amplía la información definida en el Project Charter y deja asentados los requisitos que el sistema
web deberá cubrir para la licorería E35 luego de la segunda sesión de trabajo con la administradora.
2.2 Relación con el Charter
Mientras el Project Charter recoge el encuadre general (problema, necesidad, objetivo, alcance inicial, actores y
contexto), aquí se detallan:
• requisitos de negocio y criterios operativos del local;
• requisitos funcionales y no funcionales revisados en la Entrevista 2;
• reglas de negocio, roles de acceso y restricciones técnicas;
• trazabilidad entre problemas detectados y requisitos, junto con las dudas que siguen abiertas.
Los requisitos listados en esta versión cuentan con validación de la Entrevista 2 (03/11/2026, modalidad virtual,
dirigida por Paula Camacho a Caterine Parreño), meno aquellos puntos marcados como pendientes para la
siguiente sesión.

3. Contexto del proyecto
3.1 Problema

Descripción
La licorería lleva su inventario y sus ventas diarias a mano en cuadernos y hojas sueltas. Durante las horas de mayor
movimiento se omiten apuntes de ventas, transferencias o gastos menores, lo que provoca descuadres al cerrar el día, faltantes
imprevistos de mercadería y pedidos duplicados a proveedores.

3.2 Necesidad

Descripción
Contar con una herramienta digital accesible desde el teléfono y la portátil que registre entradas y salidas de productos, ventas
por método de pago, gastos operativos y cierres de caja diarios, enviando alertas cuando el stock baje del mínimo configurado.

3.3 Objetivo

Descripción
Desarrollar una plataforma web para la licorería E35 que reemplace el registro manual de inventario, ventas y caja, permitiendo
conocer el stock disponible en cualquier momento, reducir errores en el cuadre diario y generar reportes en PDF y Excel.

## Página 3

3.4 Solución propuesta

Descripción
Una aplicación web responsiva (pensada principalmente para uso en teléfono y complementada en portátil) con conexión
permanente a internet, donde el administrador gestione catálogo, ingresos por factura, bajas y reportes, y los vendedores
consulten disponibilidad y registren ventas.

4. Stakeholders relacionados con los requisitos

ID
Stakeholder
Rol
Interés / participación
ST-01
Caterine Parreño
Administradora del
negocio
Controlar inventario y precios, autorizar compras, revisar
cierres de caja y validar requisitos (participó en
Entrevista 1 y Entrevista 2).
ST-02
María Parreño
Atención al cliente
Atender ventas en mostrador, recibir pedidos con factura y
verificar stock (participó en Entrevista 1).
ST-03
Alex Mora
Stakeholder
Acompañamiento del proyecto y revisión de viabilidad de
especificaciones.

5. Requisitos de negocio

ID
Descripción (objetivo o necesidad de negocio)
Fuente
Prioridad
Estado
RB-01
Mantener el inventario actualizado en tiempo real mediante
registro digital y alertas visuales de stock mínimo.
Entrevista 1 y 2
Alta
Validado
RB-02
Registrar las ventas según su método de pago (efectivo,
transferencia y tarjeta de crédito) y obtener el cierre de caja
diario.
Entrevista 2
Alta
Validado
RB-03
Separar los gastos operativos de caja del ingreso de
mercadería al inventario.
Entrevista 2
Alta
Validado
RB-04
Conservar el historial completo de productos y ventas
anuladas sin borrados definitivos.
Entrevista 2
Media
Validado
RB-05
Emitir reportes diarios de inventario, movimientos, bajas y
cierre de caja en PDF y Excel.
Entrevista 2
Media
Validado

6. Requisitos funcionales
6.1 Convención de identificación
Los requisitos funcionales se identifican con el prefijo RF-01 en adelante.
6.2 Matriz de requisitos funcionales

ID
Requisito funcional
Actor / usuario
Fuente
Estado
RF-01
Consultar los productos disponibles en el inventario.
Administrador /
Vendedor
Entrevista 2
Validado
RF-02
Registrar un nuevo producto indicando nombre, categoría,
precio de compra y precio de venta.
Administrador
Entrevista 2
Validado

## Página 4

ID
Requisito funcional
Actor / usuario
Fuente
Estado
RF-03
Modificar los datos de un producto existente, incluido su
precio.
Administrador
Entrevista 2
Validado
RF-04
Impedir la eliminación definitiva de productos; se conserva el
historial completo aunque el producto ya no se utilice.
Administrador
Entrevista 2
Ajustado (E2)
RF-05
Crear categorías y asignar de forma obligatoria una categoría
a cada producto.
Administrador
Entrevista 2
Validado
RF-06
Configurar de manera individual el umbral de stock mínimo
por producto y generar alerta al alcanzarlo.
Administrador
Entrevista 2
Validado
RF-07
Generar el reporte de movimientos del inventario con
exportación a PDF y Excel.
Administrador
Entrevista 2
Validado
RF-08
Registrar el ingreso de mercadería de proveedores mediante
factura.
Administrador
Entrevista 2
Validado
RF-09
Permitir el ingreso manual de productos únicamente para la
toma física inicial del inventario.
Administrador
Entrevista 2
Validado
RF-10
Registrar bajas de inventario por pérdida o deterioro.
Administrador
Entrevista 2
Validado
RF-11
Registrar devoluciones a proveedores solo cuando exista
respaldo físico de nota de crédito.
Administrador
Entrevista 2
Validado
RF-12
Registrar una venta y descontar automáticamente las
unidades del stock.
Administrador /
Vendedor
Entrevista 2
Validado
RF-13
Anular una venta sin borrar el registro (queda marcada como
anulada, devuelve el stock y no suma en reportes), sujeto a la
restricción del SRI.
Administrador
Entrevista 2
Validado con
observación
RF-14
Mostrar el detalle de ventas clasificadas por método de pago:
efectivo, transferencia y tarjeta de crédito.
Administrador /
Vendedor
Entrevista 2
Validado
RF-15
Registrar gastos de caja ajenos a pedidos de proveedores
(fundas, vasos, limpieza) afectando la caja diaria sin alterar el
inventario.
Administrador
Entrevista 2
Validado
RF-16
Ejecutar el cierre de caja y generar el reporte correspondiente.
Administrador
Entrevista 2
Validado
RF-17
Generar reportes diarios de cierre de caja e inventario.
Administrador
Entrevista 2
Validado
RF-18
Autenticar el acceso al sistema mediante usuario y
credenciales.
Administrador /
Vendedor
Entrevista 2
Validado
RF-19
Emitir el reporte de bajas desglosado por pérdida, rotura o
deterioro.
Administrador
Entrevista 2
Validado
RF-20
Resaltar visualmente en la pantalla principal e inventario los
productos con stock igual o menor al mínimo.
Administrador /
Vendedor
Entrevista 2
Validado
RF-21
Mostrar una notificación visual de confirmación después de
cada registro exitoso.
Administrador /
Vendedor
Entrevista 2
Validado
RF-22
Buscar productos por nombre, código y categoría.
Administrador /
Vendedor
Entrevista 2
Validado
RF-23
Presentar en la pantalla de inicio las gráficas de ventas diarias
antes del resto de información.
Administrador /
Vendedor
Entrevista 2
Definido

## Página 5

7. Requisitos no funcionales
7.1 Convención
Los requisitos no funcionales se identifican como RNF-01, RNF-02, etc.
7.2 Matriz de requisitos no funcionales

ID
Categoría
Requisito
Fuente
Estado
RNF-01
Disponibilidad
El sistema deberá estar disponible las 24 horas del día.
Entrevista 2
Validado
RNF-02
Usabilidad /
Portabilidad
La interfaz debe adaptarse principalmente al uso en
teléfono móvil y, de forma complementaria, en portátil.
Entrevista 2
Validado
RNF-03
Conectividad
La operación del sistema requiere conexión a internet fija y
estable; no se contempla modo sin conexión.
Entrevista 2
Validado
RNF-04
Seguridad / Acceso
El sistema contemplará acceso para 4 usuarios: 1 cuenta
de administrador y 3 cuentas de vendedores.
Entrevista 2
Validado

8. Reglas de negocio y roles
8.1 Reglas de negocio

ID
Regla de negocio
Fuente
Requisitos
relacionados
RN-01
Los gastos por compra de mercadería ingresan al inventario; los gastos
menores de caja (fundas, vasos, limpieza) solo afectan la caja.
Entrevista 2
RF-08, RF-15
RN-02
Toda mercadería de proveedores se registra con factura; el ingreso
manual solo se habilita para la toma física inicial.
Entrevista 2
RF-08, RF-09
RN-03
Las devoluciones a proveedores solo proceden si están respaldadas por
una nota de crédito física.
Entrevista 2
RF-11
RN-04
El SRI no permite anular facturas emitidas a consumidor final; solo aplican
notas de crédito cuando constan nombre y cédula.
Entrevista 2
RF-13
RN-05
Ningún producto puede eliminarse de la base; se mantiene su historial
completo.
Entrevista 2
RF-04

8.2 Roles y permisos definidos

Rol
Cantidad
Permisos
Administrador
1
Acceso completo a todos los módulos (ingresos, ediciones, bajas, gastos, cierres y
reportes). Sin eliminación de productos según RF-04.
Vendedor
3
Visualización de productos y emisión/registro de ventas; sin acceso al resto de módulos
administrativos.

9. Matriz de trazabilidad

## Página 6

Problema
Necesidad
Evidencia
Requisito
Stakeholder
P01. Dificultad para
llevar control diario de
inventario.
N01. Consultar stock
real al instante.
E1: No existe reporte de
cantidades al final del día.
RF-01, RF-07
Caterine Parreño
P02. Quiebres de stock
y pedidos duplicados.
N02. Alertas tempranas
de reposición.
E1/E2: Se avisa de memoria o
por mensajes de texto.
RF-06, RF-20
Caterine Parreño /
María Parreño
P03. Descuadre de caja
en horas pico.
N03. Registrar ventas
por método de pago y
gastos menores.
E1/E2: Se olvidan apuntes de
ventas, transferencias y
gastos.
RF-12, RF-14,
RF-15, RF-16
Caterine Parreño /
María Parreño
P04. Falta de registro de
pérdidas y mermas.
N04. Controlar bajas y
devoluciones a
proveedores.
E1/E2: Botellas rotas o
dañadas sin respaldo formal.
RF-10, RF-11,
RF-19
Caterine Parreño
P05. Pérdida de historial
si se borran productos.
N05. Mantener
trazabilidad histórica.
E2: Rechazo expreso a
eliminar productos sin
movimiento.
RF-04
Caterine Parreño
10. Preguntas y ambigüedades pendientes

ID
Requisito
Tema
Detalle pendiente
Estado
PND-01
RF-06
Stock mínimo por
producto
Caterine Parreño quedó en entregar el listado completo
del inventario con el stock mínimo de cada producto.
Pendiente de
recepción
PND-02
RF-12
Artículos de alta
rotación y bajo monto
Definir cómo agilizar el registro de productos pequeños
(cigarrillos, chicles, caramelos) en horas pico.
Pendiente de
aclaración
PND-03
RF-08
Proveedores
secundarios
Definir cómo se registrarán los costos más altos cuando
se compra de emergencia a proveedores secundarios.
Pendiente de
aclaración
PND-04
RF-13
Facturación y
anulaciones SRI
Aclarar el manejo operativo de facturas electrónicas,
anulaciones y notas de crédito con el SRI.
Pendiente de
aclaración
PND-05
RNF-01
Horario real de
atención
v0.1 indica atención de 14:00 a 01:00, mientras en E2 se
mencionó operación 24/7.
Pendiente de
confirmar
PND-06
RF-01
Base inicial de
productos
Pendiente de recibir el archivo con el detalle del catálogo
actual.
Pendiente de
recepción

11. Observaciones del equipo
1. En la Entrevista 2 se descartó la eliminación de productos; cualquier producto sin uso conservará su historial.
2. Queda pendiente recibir el listado de inventario con stocks mínimos ofrecido por Caterine Parreño.
3. Se debe profundizar en la siguiente sesión sobre la normativa del SRI para anulaciones y notas de crédito, así
como el manejo exacto de caja y descuentos.
12. Resumen de requisitos
Tipo
Cantidad
Estado
Requisitos de negocio
5
Validados (E1 / E2)
Requisitos funcionales
23
21 validados/definidos, 1 ajustado (RF-04), 1 con observación (RF-13)
Requisitos no funcionales
4
Validados (E2)
Reglas de negocio
5
Validados (E2)
