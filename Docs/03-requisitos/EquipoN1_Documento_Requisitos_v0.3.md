# EquipoN1_Documento_Requisitos_v0.3

> Convertido desde PDF mediante extracción de texto.

## Página 1

DOCUMENTO DE REQUISITOS v0.3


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
Documento de Requisitos v0.2
Versión
0.3
Fecha
16/11/2026
Estado
Validación (Entrevista 3)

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
Validación de requisitos en la Entrevista 2 con Caterine Parreño
(inventario, ventas, gastos, cierre y restricciones).
0.3
16/11/2026
Equipo N° 1
Integración de la Entrevista 3 (revisión de demo, reglas de caja por
denominaciones, pago dividido, devoluciones, compras, contactos y
ajustes).

2. Relación con el Project Charter
2.1 Propósito
Este documento amplía el encuadre del Project Charter y consolida los requisitos del sistema web para la licorería
E35 tras las tres sesiones de levantamiento, validación y revisión de demo realizadas con la administración.
2.2 Relación con el Charter
El Project Charter recoge el marco general del proyecto (problema, necesidad, objetivo, alcance inicial, actores y
contexto), mientras que aquí se detallan:
• requisitos de negocio y criterios operativos del local en su horario de 14:00 a 01:30;
• requisitos funcionales y no funcionales validados entre la Entrevista 2 (03/11/2026) y la Entrevista 3
(16/11/2026);
• reglas de negocio para caja, inventario, compras, devoluciones y registro interno de ventas;
• roles de acceso vigentes en esta versión, trazabilidad y puntos abiertos para la v0.4.

3. Contexto del proyecto
3.1 Problema

Descripción
La licorería registra manualmente sus entradas, salidas, ventas y gastos en cuadernos y hojas sueltas. En horarios nocturnos y
fines de semana (de 14:00 a 01:30) la alta rotación dificulta anotar cada operación, generando descuadres de caja al cierre,
omisiones en transferencias y faltantes o duplicaciones al reponer mercadería.

3.2 Necesidad

Descripción
Disponer de un sistema web ágil, usable desde teléfono y portátil, que controle el inventario al instante, agilice el cobro con pago
dividido y cálculo de vuelto, permita cuadrar la caja por denominaciones sin depender del día calendario y organice compras,
contactos y reportes.

3.3 Objetivo

Descripción
Desarrollar una plataforma web para la licorería E35 que sustituya el control manual de inventario, ventas internas, compras y
caja, facilitando el seguimiento del stock mínimo, la trazabilidad por producto (kardex) y la descarga de reportes operativos.

## Página 3

3.4 Solución propuesta

Descripción
Una aplicación web responsiva con conexión a internet fija y estable que integre módulos de inventario, ventas internas (sin
conexión directa al SRI), compras con referencia del último precio, caja con conteo por denominaciones, gastos, contactos,
devoluciones y administración de usuarios.

4. Stakeholders relacionados con los requisitos

ID
Stakeholder
Rol
Interés / participación
ST-01
Caterine Parreño
Administradora del
negocio
Supervisar inventario y precios, autorizar compras,
devoluciones y cierres de caja; validó requisitos y demo
(E1, E2 y E3).
ST-02
María Parreño
Atención al cliente
Atender ventas en mostrador, recibir pedidos con factura y
revisar stock (participó en E1).
ST-03
Alex Mora
Stakeholder
Seguimiento del proyecto y revisión de viabilidad de
especificaciones.

5. Requisitos de negocio

ID
Descripción (objetivo o necesidad de negocio)
Fuente
Prioridad
Estado
RB-01
Mantener el inventario actualizado en tiempo real con alertas
visuales de stock mínimo y consulta de movimientos por
producto.
Entrevista 1, 2 y 3
Alta
Validado
RB-02
Registrar las ventas internas con pago dividido (efectivo,
transferencia y tarjeta de crédito) y cálculo automático de
vuelto.
Entrevista 2 y 3
Alta
Validado
RB-03
Ejecutar el cierre de caja por corte de la administradora (sin
ligarse al día calendario) mediante conteo por
denominaciones.
Entrevista 3
Alta
Validado
RB-04
Mantener trazabilidad de costos usando el último precio de
compra y conservar el historial completo de productos sin
borrados.
Entrevista 2 y 3
Alta
Validado
RB-05
Separar los gastos operativos de caja del inventario,
manteniendo pendiente la definición de pagos a proveedores
desde caja.
Entrevista 2 y 3
Media
Pendiente de
confirmar
RB-06
Generar reportes descargables de inventario, movimientos,
bajas, contactos y cuadros de caja.
Entrevista 2 y 3
Media
Validado

6. Requisitos funcionales
6.1 Convención de identificación
Los requisitos funcionales se identifican desde RF-01 hasta RF-36.
6.2 Matriz de requisitos funcionales

## Página 4

ID
Requisito funcional
Actor / usuario
Fuente
Estado
RF-01
Consultar los productos disponibles en el inventario.
Administrador /
Vendedor /
Contador
Entrevista 2
Validado
RF-02
Registrar un producto nuevo indicando nombre, categoría,
precio de compra y precio de venta.
Administrador
Entrevista 2
Validado
RF-03
Modificar los datos de un producto existente, incluido su
precio.
Administrador
Entrevista 2
Validado
RF-04
Impedir la eliminación de productos; se conserva el historial
completo aunque no se utilicen.
Administrador
Entrevista 2
y 3
Ajustado (E2),
reiterado (E3)
RF-05
Crear categorías y asignar obligatoriamente una categoría a
cada producto.
Administrador
Entrevista 2
Validado
RF-06
Configurar de forma individual el umbral de stock mínimo por
producto y generar alerta al alcanzarlo.
Administrador
Entrevista 2
Validado
RF-07
Generar el reporte de movimientos del inventario exportable
en PDF y Excel.
Administrador /
Contador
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
toma física inicial.
Administrador
Entrevista 2
Validado
RF-10
Módulo unificado de bajas y ajustes de inventario (incluye
RF-33): registrar bajas por pérdida, rotura, deterioro o
devolución dañada.
Administrador
Entrevista 2
y 3
Unificado (E3)
RF-11
Registrar devoluciones a proveedores solo cuando exista
nota de crédito física de respaldo.
Administrador
Entrevista 2
Validado
RF-12
Registrar una venta interna y descontar automáticamente las
unidades del stock.
Administrador /
Vendedor
Entrevista 2
y 3
Validado
RF-13
Anular venta sin borrar el registro (queda marcada como
anulada, devuelve stock y no suma en reportes).
Administrador
(autoriza)
Entrevista 2
y 3
Pendiente de
confirmar
RF-14
Mostrar el detalle de ventas por método de pago: efectivo,
transferencia y tarjeta de crédito.
Administrador /
Vendedor /
Contador
Entrevista 2
Validado
RF-15
Registrar gastos de caja operativos (fundas, vasos, limpieza)
que afectan la caja sin ingresar al inventario.
Administrador
(autoriza)
Entrevista 2
y 3
Validado con
observación
RF-16
Ejecutar el cierre de caja y generar su reporte. Lo realiza la
administradora contabilizando ventas hasta ese momento
(no ligado al día calendario).
Administrador
Entrevista 3
Ajustado (E3)
RF-17
Generar reportes de cierre de caja e inventario por cada
cierre ejecutado por la administradora.
Administrador /
Contador
Entrevista 3
Ajustado (E3)
RF-18
Iniciar sesión con usuario y credenciales.
Todos los roles
Entrevista 2
Validado
RF-19
Emitir el reporte de bajas desglosado por pérdida, rotura o
deterioro.
Administrador /
Contador
Entrevista 2
Validado

## Página 5

ID
Requisito funcional
Actor / usuario
Fuente
Estado
RF-20
Resaltar visualmente en la pantalla principal e inventario los
productos con stock igual o menor al mínimo.
Administrador /
Vendedor
Entrevista 2
Validado
RF-21
Mostrar notificación visual de confirmación después de un
registro exitoso.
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
Pantalla de inicio: mostrar primero gráficas de ventas del
turno/día y luego el resto de información.
Administrador /
Vendedor
Entrevista 2
Definido
RF-24
Impedir que el vendedor aplique descuentos o modifique
precios; solo el administrador puede hacerlo con permisos
en casos especiales.
Administrador
Entrevista 3
Definido (E3)
RF-25
Permitir pago dividido de una venta entre efectivo,
transferencia y/o tarjeta de crédito, restando del total el valor
de cada método.
Administrador /
Vendedor
Entrevista 3
Definido (E3)
RF-26
Ingresar el efectivo entregado por el cliente al cobrar y
calcular automáticamente el vuelto.
Administrador /
Vendedor
Entrevista 3
Definido (E3)
RF-27
Cuadre de caja con casillas por denominación (billetes de
20, 10, 5, 1 dólar y monedas), calculando sobrante o faltante.
Administrador
Entrevista 3
Definido (E3)
RF-28
Apertura de caja única al inicializar el sistema; tras cada
cierre, la siguiente venta abre automáticamente la nueva
caja con fondo inicial fijo o cero.
Administrador
Entrevista 3
Definido (E3)
RF-29
Módulo de devoluciones de clientes: registrar motivo y
autorización del administrador; si el producto está en buen
estado reingresa al stock vendible y si está roto/dañado pasa
a baja (RF-10).
Administrador
(autoriza)
Entrevista 3
Definido (E3)
RF-30
Módulo de gastos con detalle (consumo interno / operativos);
la inclusión de pagos a proveedores desde el fondo de caja
queda pendiente de confirmar.
Administrador
(autoriza)
Entrevista 3
Pendiente de
confirmar
RF-31
Módulo de contactos: registrar y editar clientes (cédula,
dirección, teléfono, correo) y proveedores (nuevos y cambios
de datos).
Administrador
Entrevista 3
Definido (E3)
RF-32
Módulo de compras: seleccionar proveedor, ingresar
productos, cantidad y precio; al seleccionar el producto se
muestra automáticamente el último precio de compra como
referencia.
Administrador
Entrevista 3
Definido (E3)
RF-33
Administración de usuarios y configuración de permisos por
rol (3 roles: Administrador, Vendedor y Contador).
Administrador
Entrevista 3
Definido (E3)
RF-34
Reportes descargables de productos, proveedores, clientes y
cuadros de caja en formato PDF y CSV.
Administrador /
Contador
Entrevista 3
Definido (E3)

## Página 6

7. Requisitos no funcionales
7.1 Convención
Los requisitos no funcionales se identifican desde RNF-01 hasta RNF-05.
7.2 Matriz de requisitos no funcionales

ID
Categoría
Requisito
Fuente
Estado
RNF-01
Disponibilidad
Disponibilidad técnica del sistema web las 24 horas
(horario de atención del local: 14:00 a 01:30).
Entrevista 2 y
3
Validado
RNF-02
Usabilidad /
Portabilidad
Dispositivo principal de uso: teléfono móvil; dispositivo
complementario: portátil.
Entrevista 2
Validado
RNF-03
Conectividad
Uso permanente con internet fijo y estable; no se
contempla operación sin conexión.
Entrevista 2
Validado
RNF-04
Seguridad / Acceso
Usuarios previstos en v0.3: 1 administrador, 3 vendedores
y rol contador (cantidad de cuentas de contador pendiente
de confirmar).
Entrevista 2 y
3
Validado con
observación
RNF-05
Usabilidad /
Rendimiento
Interfaz ágil e intuitiva para que el vendedor seleccione
productos rápidamente sin demorar la venta en horas
pico.
Entrevista 3
Validado

8. Reglas de negocio y roles
8.1 Reglas de negocio

ID
Regla de negocio
Fuente
Requisitos
relacionados
RN-01
Los gastos operativos de caja (fundas, vasos, limpieza) no ingresan al
inventario; el pago a proveedores desde caja queda pendiente de
confirmar.
Entrevista 2 y 3
RF-15, RF-30
RN-02
La mercadería de proveedores ingresa con factura; el ingreso manual
aplica solo a la toma física inicial.
Entrevista 2
RF-08, RF-09
RN-03
Las devoluciones a proveedores proceden únicamente con nota de
crédito física.
Entrevista 2
RF-11
RN-04
El sistema solo registra la venta interna; la facturación electrónica y
declaraciones ante el SRI se realizan por fuera. El SRI no permite anular
facturas a consumidor final.
Entrevista 2 y 3
RF-12, RF-13
RN-05
El horario de atención es de 14:00 a 01:30; el cierre de caja no sigue el
día calendario y las ventas posteriores al cierre pasan a la siguiente caja.
Entrevista 3
RF-16, RF-28
RN-06
Todo faltante de caja se descuenta al vendedor en turno; los sobrantes se
registran y se revisan mediante inventarios periódicos.
Entrevista 3
RF-27

## Página 7

ID
Regla de negocio
Fuente
Requisitos
relacionados
RN-07
El costo de los productos se calcula por último precio de compra (no
promedio ponderado), separado del precio de venta vigente.
Entrevista 3
RF-32
RN-08
No habrá conexión al SRI para validación de datos; los datos del cliente
se registran en el momento cuando se requieren.
Entrevista 3
RF-31
RN-09
Para registrar una compra o venta con datos, el proveedor o cliente debe
estar registrado previamente.
Entrevista 3
RF-31, RF-32

8.2 Roles y permisos definidos (3 roles en v0.3)

Rol
Cantidad
Permisos
Administrador
1
Acceso completo a todos los módulos (incluidos bajas/ajustes RF-10/RF-33, compras,
precios, descuentos y cierres de caja). Autoriza devoluciones, anulaciones y gastos de
caja.
Vendedor
3
Consulta de catálogo y registro de ventas internas con pago dividido y cálculo de vuelto.
No aplica descuentos ni modifica precios; requiere autorización del Administrador para
gastos de caja, devoluciones y anulaciones.
Contador
Pendiente
Revisión de facturas y reportes en v0.3; se definirá en la siguiente entrevista.

9. Matriz de trazabilidad

Problema
Necesidad
Evidencia
Requisito
Stakeholder
P01. Descuadres en
ventas nocturnas y de
madrugada.
N01. Cerrar caja por
corte sin atarse al día
calendario.
E3: Ventas de tarde, noche y
madrugada (14:00 a 01:30).
RF-16, RF-27,
RF-28
Caterine Parreño
P02. Errores al calcular
vuelto y pagos mixtos.
N02. Registrar pago
dividido y calcular vuelto
automático.
E3: Clientes pagan
combinando efectivo y
transferencia.
RF-25, RF-26
Caterine Parreño
P03. Falta de control
sobre cambios de costo
y proveedores.
N03. Consultar último
precio de compra y
gestionar contactos.
E3: Variación frecuente de
precios en cerveza y licores.
RF-31, RF-32,
RF-34
Caterine Parreño
P04. Mermas, roturas y
devoluciones sin
control.
N04. Unificar
bajas/ajustes y controlar
devoluciones.
E2/E3: Botellas dañadas no
deben volver a stock
vendible.
RF-10, RF-19,
RF-29
Caterine Parreño
P05. Descuentos no
autorizados en
mostrador.
N05. Restringir precios y
descuentos al
administrador.
E3: El vendedor no debe
modificar precios
establecidos.
RF-24, RF-35
Caterine Parreño

10. Preguntas y ambigüedades pendientes

ID
Requisito
Tema
Detalle
Estado
PND-01
RF-06
Stock mínimo por
producto
Caterine Parreño entregará el listado completo del
inventario con el stock mínimo por producto.
Pendiente de
recepción

## Página 8

ID
Requisito
Tema
Detalle
Estado
PND-02
RF-12
Artículos de baja
escala
Definir si se requiere algún atajo adicional para
productos pequeños (cigarrillos, chicles) en horas pico.
Pendiente de
confirmar
PND-03
RF-15 /
RF-30
Pagos a proveedores
desde caja
Confirmar si los pagos a proveedores realizados desde
el fondo de caja se registran en el módulo de gastos o
aparte.
Pendiente de
confirmar
PND-04
RF-13
Anulación de ventas y
SRI
Definir el manejo exacto de RF-13 considerando que el
sistema solo registra ventas internas y el SRI no anula
consumidor final.
Pendiente de
confirmar
PND-05
RNF-01
Horario real de
operación
Confirmado en 14:00 a 01:30 (2:00 p. m. a 1:30 a. m.).
Resuelto (v0.3)
PND-06
RF-01
Base inicial de
productos
Recepción del detalle final de inventario y stocks
mínimos.
Pendiente de
recepción
PND-07
RF-31
Protección de datos
Revisar exigencias de la Ley de Protección de Datos
del Ecuador al registrar clientes en el momento.
Pendiente de
revisión
PND-08
RF-35
Continuidad del rol
Contador
Se mantienen 3 roles en la v0.3.
Pendiente (v0.4)
PND-09
RF-29
Producto devuelto
dañado
Confirmado: no reingresa al stock vendible, pasa
directamente a baja (RF-10).
Resuelto (v0.3)
PND-10
General
Comentarios de la
demo
Entrega de la grabación de la demo de E3 y
observaciones finales de Caterine Parreño.
Pendiente de
recepción
PND-11
RF-01
Cantidad real del
catálogo
Aclarar discrepancia entre 128 productos cargados en
demo (125) y más de 200 mencionados en v0.1.
Pendiente de
confirmar

11. Observaciones del equipo
1. El sistema queda acotado a registro interno de ventas, dejando la facturación electrónica ante el SRI en el flujo
externo del local.
2. Quedan abiertos para cierre en v0.4 el tratamiento de gastos a proveedores desde caja, el manejo exacto de
RF-13 y la cantidad definitiva de productos del catálogo.
3. Queda pendiente la revisión e implementación de medidas de protección y seguridad de datos del sistema.

12. Resumen de requisitos

Tipo
Cantidad
Estado
Requisitos de negocio
6
5 validados, 1 pendiente de confirmar (RB-05)
Requisitos funcionales
34
29 validados/definidos/ajustados, 2 unificados (RF-10/RF-33), 3
pendientes/con observación
Requisitos no funcionales
5
4 validados, 1 con observación (RNF-04)
Reglas de negocio
9
Validadas (E2 / E3)
