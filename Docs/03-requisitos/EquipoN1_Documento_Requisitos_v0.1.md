# EquipoN1_Documento_Requisitos_v0.1

> Convertido desde PDF mediante extracción de texto.

## Página 1

DOCUMENTO DE REQUISITOS v0.1
Asignatura
Ingeniería de Requerimientos
Proyecto
Inventario E35
Equipo
Equipo N° 1
Integrantes
Gabriel Guambo - SCRUM Master
Naomi Vallejo - Tester/Product Owner
Katherine Santamaria - Backend
Paula Camacho - Frontend
Misael Quishpe – Full Stack
Doménica Viscarra - Diseñadora UX/UI.
Alex Mora - Stakeholder
Stakeholder principal
Caterine Parreño / Administradora del negocio
Versión
0.1
Fecha
03/11/2026
Estado
Borrador — Pendiente de validación

## Página 2

1. Control de versiones
Versión
Fecha
Responsable
Descripción
0.1
 16/10/2026
Equipo
Primera versión de requisitos obtenidos mediante
el proceso de elicitación
 0.2
 20/10/2026
 Equipo

Segunda versión de requisitos obtenidos mediante
el proceso de Levantamiento de Requerimientos
 0.3
 03/11/2026
 Equipo

Tercera versión de Requisitos v0.1, complemento
del Project Charter, elaborado por el equipo.
2. Relación con el Project Charter
2.1 Propósito
Este documento complementa el Project Charter mediante la identificación y documentación inicial
de los requisitos que deberá satisfacer la solución propuesta.
2.2 Relación con el Charter
El Project Charter define principalmente:
•
problema;
•
necesidad;
•
objetivo;
•
alcance inicial;
•
stakeholders;
•
contexto del proyecto.
El presente documento profundiza en:
•
requisitos de negocio;
•
requisitos funcionales;
•
requisitos no funcionales;
•
reglas de negocio;
•
trazabilidad de los requisitos.
Importante: los requisitos contenidos en esta versión aún no han sido validados formalmente por
el stakeholder.

## Página 3

3. Contexto del proyecto
3.1 Problema
Descripción
El inventario llevado actualmente presenta limitaciones operativas, la persona encargada
experimente complicaciones frecuentes al momento de ordenar y reponer los productos, lo que
genera desabastecimiento.

3.2 Necesidad
Descripción
Desarrollar un sistema de inventario digitalizado basado en una página web para automatizar los
procesos de la licenciaría, que permita registrar de manera sencilla la entrada y salida de productos
necesarios en la licorería además de evitar desabastecimientos.

3.3 Objetivo
Descripción
Desarrollar una plataforma digital para el control del inventario de la licorería E35 que registre la
entrada y salida de productos y notifique a los dueños la falta de stock mediante alertas de
productos por acabarse, evitando así pérdidas en las ventas semanales.

3.4 Solución propuesta
Descripción
Una página web que reemplace el registro manual de inventario, mejorando la organización de
productos y optimizando el tiempo de las personas involucradas.

4. Stakeholders relacionados con los requisitos
ID
Stakeholder
Rol
Interés / necesidad
ST-01
Caterine Parreño
Administradora del
negocio
Supervisar las ventas, controlar el
inventario y generar reportes
ST-02
María Parreño
Atención del cliente
Registrar pedidos y ventas, verificar
disponibilidad de los productos
ST-03
 Alex Mora
Stakeholder
Especificaciones claras y requerimientos
viables

## Página 4

5. Requisitos de negocio
ID
Descripción (objetivo o necesidad de
negocio)
Fuente
Prioridad
Estado
RB-01
Control del stock en tiempo real mediante
un registro digital y alertas de stock mínimo
 Entrevista 3
Pendiente
 Validado
RB-02
Registrar las ventas con múltiples formas
de pago y realizar el cierre de caja diario
 Entrevista 3
Pendiente
Validado
RB-03
Operar el sistema de manera
ininterrumpida desde teléfonos móviles y
laptops
 Entrevista 3
Pendiente
Validado
RB-04
Separación de gastos operativos de caja
con el control del inventario
Entrevista 3
Pendiente

Validado
RB-05
Respaldar la base de datos diariamente
Entrevista 3
Pendiente

Validado
6. Requisitos funcionales
6.1 Convención de identificación
Los requisitos funcionales se identifican como RF-01, RF-02, RF-03, etc.
6.2 Matriz de requisitos funcionales
ID
Requisito funcional
Actor / usuario
Fuente
Estado
RF-01
 El sistema deberá permitir al usuario
consultar los productos del
inventario.
 Administrador
 Entrevista 2
Validado
RF-02
El sistema deberá permitir al
administrador registrar un producto
nuevo en el inventario (Código,
Descripción, Precio, Margen
ganancia, Categoría, IVA, Stock
mínimo).
Administrador

Entrevista 3
Validado
RF-03
 El sistema deberá permitir al
administrador modificar los datos de
un producto.
 Administrador
 Entrevista 2

 Validado

RF-04
 El sistema deberá permitir al
administrador crear categorías y
asignar opcionalmente una categoría
a cada producto
 Administrador
 Entrevista 2

 Validado

RF-05
 El sistema deberá permitir al
administrador configurar el umbral
de stock mínimo de cada producto de
forma individual y recibir una alerta
al llegar al mínimo.
 Administrador
 Entrevista 2

 Validado

## Página 5

RF-06
El sistema deberá mostrar el reporte
de movimientos del inventario en
documento XLS y PDF
 Administrador
 Entrevista 2
 Validado

RF-07
El sistema deberá permitir registrar
el ingreso de la mercadería
entregada por los proveedores.
Administrador
 Entrevista 2

 Requiere
modificación
RF-08
 El sistema deberá permitir registrar
una venta y anularla.

Administrador
 Entrevista 2

 Validado

RF-09
 El sistema deberá mostrar al usuario
las ventas por método de pago.
 Administrador
 Entrevista 2

 Validado

RF-10
 El sistema deberá permitir registrar
gastos que no correspondan a
pedidos a proveedores
 Administrador
 Entrevista 2

 Validado

RF-11
El sistema deberá permitir realizar el
cierre de caja y generar su reporte
cuando sea necesario.
 Administrador
 Entrevista 2

 Validado

RF-12
El sistema deberá requerir al usuario
el ingreso de sus credenciales
(nombre de usuario y contraseña)
para iniciar sesión.
Administrador/
vendedores
Entrevista 3
Validado

7. Requisitos no funcionales
7.1 Convención
Los requisitos no funcionales se identifican como RNF-01, RNF-02, RNF-03, etc.
7.2 Matriz de requisitos no funcionales
ID
Categoría
Requisito
Fuente
Estado
RNF-01
 Disponibilidad
 El sistema deberá estar
disponible las 24 horas del día. Se
excluyen los mantenimientos
programados y avisados al
administrador y las fallas de
internet
 Entrevista 2

Validado
RNF-02
 Usabilidad
El sistema deberá resaltar
visualmente en la pantalla de
inventario aquellos productos
cuyo stock actual sea igual o
menor al umbral mínimo
establecido
 Entrevista 2

Validado
RNF-03
 Usabilidad

 El sistema deberá encontrar
productos por nombre, código o
categoría sin distinguir
mayúsculas, minúsculas ni tildes,
y admitir coincidencia parcial.
 Entrevista 2
Validado

## Página 6

RNF-04
 Accesibilidad
 El sistema deberá mostrar una
notificación visual de
confirmación al usuario tras el
registro exitoso de cualquier
transacción o cambio en el
sistema
 Entrevista 2

Validado
RNF-05
 Disponibilidad
 El sistema requerirá una
conexión a internet estable y fija
de manera permanente para
operar en línea, debido al alto
porcentaje de clientes que pagan
mediante transferencias.
 Entrevista 2

Validado
RNF-06
Usabilidad
 El sistema deberá presentar
todos los montos de dinero con el
símbolo $ y exactamente dos
decimales.
 Entrevista 1
Pendiente
RNF-07
Compatibilidad
El sistema deberá permitir
descargar los reportes de
movimientos de inventario en
formato PDF y XLS.
Entrevista 2
Validado
RNF-08
Usabilidad
El sistema deberá presentar una
pantalla de inicio con un resumen
visual que incluya gráficas, avisos
y accesos directos antes de
mostrar el resto de la información
del inventario.
Entrevista 2
Validado
RNF-09
Rendimiento
El sistema deberá procesar las
transacciones de venta y las
consultas de inventario en menos
de 4 segundos.
Entrevista 1
Pendiente
RNF-10
Seguridad
El sistema deberá asignar la fecha
y hora de registro de cada
transacción desde el reloj del
servidor, sin que el usuario pueda
modificarla.
Entrevista 1
Pendiente
RNF-11
Compatibilidad
El sistema deberá poder usarse
desde los navegadores (Chrome,
Edge, Mozilla), en sus dos últimas
versiones estables, en
computadores de escritorio,
portátiles y teléfonos.
Entrevista 2
Validado
parcialmente
RNF-12
Rendimiento
El sistema deberá bloquear
valores negativos, letras y
decimales inválidos en cantidades
de inventario y valores
monetarios, y mostrar una
ventana emergente de
advertencia.
Entrevista 1
Pendiente

## Página 7

RNF-13
Seguridad
El sistema deberá almacenar las
contraseñas cifradas.
Entrevista 1
Pendiente
RNF-14

Seguridad

El sistema deberá exigir un inicio
de sesión individualizado
mediante credenciales únicas
(nombre de usuario y contraseña)
para cada una de las 4 cuentas del
sistema (1 cuenta de
administrador y 3 cuentas de
vendedores).
Entrevista 3

Validado

RNF-15
Confiabilidad
El sistema deberá evitar un stock
negativo o inconsistente cuando
dos usuarios operen sobre el
mismo producto al mismo tiempo
Entrevista 1
Pendiente
Categorías posibles: rendimiento, seguridad, usabilidad, disponibilidad, compatibilidad, mantenibilidad,
escalabilidad y accesibilidad.
8. Reglas de negocio
Convención: RN-01, RN-02, RN-03, etc.
ID
Regla de negocio
Fuente
Requisitos
relacionados
RN-01
Prohibir la eliminación definitiva de los
productos, solo se permite su
desactivación
 Entrevista 3
 RF-04, RF-05
RN-02
Exigir nota de crédito obligatoria para
habilitar la devolución del producto
 Entrevista 3
 RF-13
RN-03
Prohibir la anulación de facturas a
consumidor final
 Entrevista 3
 RF-16
RN-04
Registrar insumos del local sin afectar el
inventario
 Entrevista 3
 RF-19
RN-05
Limitar al rol de vendedor a la facturación y
la consulta
 Entrevista 3
 RF-08, RF-14
RN-06
La asignación de la categoría es opcional al
registrar un producto
Entrevista 3
RF-02, RF-05, RNF-01
RN-07
Exigir una justificación para el registro de
bajas por rotura o deterioro
Entrevista 3
RF-12, RF-22

## Página 8

9. Matriz de trazabilidad
9.1 Trazabilidad hacia la fuente
Requisito
Fuente
Pregunta / evidencia
Necesidad relacionada
 RF01.
Inventario
digitalizado de
productos.
 Entrevista a la
administradora de la
licorera E35.
 E01: No se puede llevar
un control diario de la
mercadería.
 N01: Disponer de un
inventario actualizado.
 RF02.
Notificación de
stock mínimo.
 Entrevista a la
administradora de la
licorera E35.

 E02: No existe un
inventario para revisar
los productos faltantes.
 N02: Identificar los
productos faltantes.
 RF03.
Organización
de productos
por categorías.
 Entrevista a la
administradora de la
licorera E35.

 E02: Existe dificultad
para controlar los
productos disponibles.
 N03: Mejorar la gestión
y el control de
mercadería.
 RF04. Registro
de datos para
verificar el
abastecimiento
diario.
 Entrevista a la
administradora de la
licorera E35.

 E04: El personal no
dispone de un reporte
con las cantidades de
productos.
 N04: Revisar
constantemente los
productos disponibles.
 RF05. Acceso
para registrar
nuevos
productos.
 Entrevista a la
administradora de la
licorera E35.

 E05: En días de alta
afluencia se dificulta
registrar las ventas.
 N05: Reducir el tiempo
de registro.
 RF06. Registro
de productos
vendidos.
 Entrevista a la
administradora de la
licorera E35.

 E06: Los productos
pequeños tienen alta
rotación y no siempre se
registran.
 N06: Mejorar el registro
de ventas y productos
pequeños.
 RF07. Módulo
de registro de
gastos.
 Entrevista a la
administradora de la
licorera E35.

E07: Los gastos se
registran de memoria al
finalizar el día.
 N07: Registrar los gastos
diarios sin depender de
la memoria.
 RF08.
Generación de
reportes de
ventas y
rotación.
 Entrevista a la
administradora de la
licorera E35.

 E08: No existe un
historial de los productos
con mayor rotación.
 N08: Identificar los
productos más vendidos.
RF09.
Actualización
dinámica del
stock.
 Entrevista a la
administradora de la
licorera E35.

E09: El proceso manual
impide actualizar el stock
al instante.
N09: Disponer de una
actualización automática
del stock.
RF10. Registro
de entrada de
mercadería.
 Entrevista a la
administradora de la
licorera E35.

E10: Los pedidos tardíos
obligan a recurrir a
proveedores alternativos.
N10: Mejorar el control
de la mercadería
recibida.

## Página 9

10. Matriz de trazabilidad completa
Recorrido: Problema → Necesidad → Evidencia → Requisito.
Problema
Necesidad
Evidencia
Requisito
Tipo
Stakeholde
r
 P01. Dificultad
en el control del
inventario.
 N01. Mantener
el inventario
actualizado.
 E01. No se
puede llevar un
control diario
de la
mercadería.
 RF01.
Inventario
digitalizado de
productos.

Funciona
l
 María
Parreño

 P02. Falta de
control
periódico de
productos
disponibles.
 N02. Identificar
productos
faltantes.
 E02. No existe
un inventario
para consultar
productos
faltantes.
 RF02.
Notificación de
stock mínimo.

Funciona
l
María
Parreño

 P02. Falta de
control de
productos
disponibles.
 N03. Mejorar la
gestión de
mercadería.
 E02. Dificultad
para consultar
los productos
disponibles.
 RF03.
Organización
de productos
por categorías.

Funciona
l
María
Parreño

 P04.
Desconocimient
o de las
cantidades
disponibles.
 N04. Revisar
constantemente
los productos.
 E04. No existe
un reporte de
cantidades de
productos.
 RF04. Registro
de datos para
verificar el
abastecimiento
.

Funciona
l
María
Parreño

 P05.
Confusiones al
registrar las
ventas.
 N05. Reducir el
tiempo de
registro.
 E05. Dificultad
para registrar
ventas en días
concurridos.
 RF05. Acceso
para registrar
nuevos
productos.

Funciona
l
María
Parreño

 P06. Falta de
control de
productos
pequeños.
 N06. Mejorar el
registro de
ventas.
 E06. Los
productos
pequeños se
venden
frecuentement
e y no se
registran.
 RF06. Registro
de productos
vendidos.

Funciona
l
María
Parreño

 P07. Falta de
registro formal
de gastos.
 N07. Registrar
los gastos
diarios.
 E07. Los gastos
se anotan de
memoria al
finalizar el día.
 RF07. Módulo
de registro de
gastos.

Funciona
l
María
Parreño

 P08. Falta de
información
histórica de
ventas.
 N08. Identificar
los productos
con mayor
rotación.
 E08. No existe
un historial de
productos más
vendidos.
 RF08.
Reportes de
ventas y
rotación.

Funciona
l
Caterine
Parreño

P09.
Desactualización
del stock por
procesos
manuales.
N09. Actualizar
automáticament
e el stock.
E09. El stock no
se actualiza al
instante.
RF09.
Actualización
dinámica de
entradas y
salidas.
Funciona
l
María
Parreño

## Página 10

P10. Pérdida de
ventas por
planificación
inadecuada de
pedidos.
N10. Mejorar el
control de
mercadería
recibida.
E10. Se recurre
a proveedores
alternativos
con precios
más elevados.
RF10. Registro
de entrada de
mercadería.
Funciona
l
Caterine
Parreño

11. Preguntas y ambigüedades pendientes
ID
Requisito
relacionado
Duda / ambigüedad
Pregunta para el stakeholder
Estado
Q-01
 RF-16

 Se necesitan notas de
crédito para registrar
devoluciones a
proveedores
 ¿Considera necesario poder
registrar devoluciones de
proveedores?
Pendiente de
aclaracion
Q-02
 RF-13
 Se necesitan notas de
crédito para registrar
devoluciones a clientes
solo con factura con
datos
¿Considera necesario el
ingreso de devoluciones que
realizan los clientes?
 Pendiente de
aclaración

Q-03
 RF-11
 Aclarar si es de forma
de factura o manual
 ¿Qué tan complicado es el
ingreso mediante factura,
cómo se realiza?
 Pendiente de
aclaracion

Q-04
 RF-19
 Aclarar exactamente
cuales gastos no
corresponden al
inventario, pero
pertenecen a la caja
diaria
 ¿A qué se refiere con gastos
que no ingresa al inventario,
pero si a la caja diaria?
Pendiente de
aclaración
Q-05
 RF-10
 En el tema de reportes
hay que aclarar
exactamente que
incluirá y como será el
formato para PDF y para
XLS
 ¿Para los reportes nos
podría aclarar que debería
incluir un reporte?, ¿Qué
considera importante saber
al final del día?
Pendiente de
aclaración
12. Estado de los requisitos
Todos los requisitos inician como "Pendiente de validación". Estados posibles en versiones
posteriores:
Estado
Significado
Pendiente de validación
Aún no revisado por el stakeholder
Validado
Aprobado por el stakeholder
Requiere modificación
El stakeholder solicitó cambios
Rechazado
El stakeholder descartó el requisito
Pendiente de aclaración
Existe una duda que debe resolverse

## Página 11

ID
Requisito
Estado
RF-01
 El sistema deberá permitir consultar los productos del
inventario
Validado
RF-02
 El sistema deberá permitir al administrador registrar
un producto nuevo en el inventario
Validado
RF-03
El sistema deberá permitir al administrador modificar
los datos de un producto
Validado
 RF-04
 El sistema deberá permitir al usuario desactivar un
producto cuando este cuente con historial
 Validado
 RF-05
 El sistema deberá permitir al usuario Administrador
eliminar permanentemente un producto
Rechazado
RF-06
El sistema deberá permitir al administrador crear
categorías
Validado
RF-07
El sistema deberá permitir al administrador el precio de
venta de forma individual
Validado
RF-08
El sistema deberá permitir registrar bajas de inventario
por perdida, rotura o deterioro
Validado
RF-09
El sistema deberá permitir registrar una venta
Validado
RF-10
El sistema deberá mostrar al usuario las ventas por
método de pago
Validado
RF-11
El sistema deberá permitir registrar gastos que no
corresponden a pedidos a proveedores
Requiere modificación
RF-12
EL sistema deberá permitir realizar al cierre de cajas y
generar su reporte
Validado
RF-13
El sistema deberá requerir credenciales para iniciar
sesión
Validado

13. Observaciones del equipo
En esta versión se han identificado los siguientes aspectos que requieren aclaración durante la
próxima sesión con el stakeholder:
1. Aclarar con los stakeholders la normativa, los requisitos y el funcionamiento de integración
con el SRI para el diseño y correcto funcionamiento del módulo de facturación.
2. Se debe detallar con precisión cuáles son los gastos operativos que no corresponden al
inventario pero que sí afectan directamente a la caja diaria (como la compra de vasos,
fundas o artículos de limpieza).
3. Aclarar exactamente qué incluirá el reporte y cómo será el formato de diseño y
estructuración para las descargas en PDF y XLS (Excel).



14. Resumen de requisitos
Tipo
Cantidad
Estado

## Página 12

Requisitos de negocio
 5
Validado
Funcionales
 12
Validado / Con observaciones (Diversos estados: Validados,
Requieren modificación, etc.)
No funcionales
 15
 Validado / Pendiente
Reglas de negocio
 7
Validado

15. Declaración de Uso de Inteligencia Artificial
Para la elaboración de este documento se utilizó la herramienta de Inteligencia Artificial Gemini
exclusivamente como apoyo para la redacción de los requerimientos del sistema. Todo el contenido
fue revisado, analizado y validado por el equipo de trabajo antes de su entrega.
