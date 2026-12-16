# Documento de elicitacion Version 0.3

## Página 1

### DOCUMENTO DE ELICITACIÓN DE REQUERIMIENTOS

### Versión 0.3 — Planificación y Resultados de la Elicitación

### 1. Información general del proyecto

### 1.1 Integrantes y roles

### 2. Contexto del proyecto

### 2.1 Descripción inicial

### Conocer el proceso existente de inventario de la licorería E35 y profundizar en las reglas de

### caja, ventas, devoluciones, gastos, compras y facturación que debe cubrir la solución web

| Integrante | Rol dentro del<br>equipo | Responsabilidad durante la elicitación |
| --- | --- | --- |
| Gabriel<br>Guambo | SCRUM Master | Planifica el trabajo, gestoi na el flujo del equipo y<br>mantei ne informado al cliente o a los stakeholders. |
| Naomi Vallejo | Tester / Product<br>Owner | Revisa que el sistema funcione correctamente y sin<br>errores antes de llegar al cliente. |
| Katherine<br>Santamaría | Backend | Desarrolla la lógica del sistema y la gestói n de los<br>datos. |
| Paula Camacho | Frontend | Construye la parte visible del sistema, con la que<br>interactúa la persona usuaria. |
| Misael Quishpe | Full Stack | Cubre tanto frontend como backend, aportando<br>flexibilidad al equipo. |
| Doménica<br>Viscarra | Diseñadora<br>UX/UI | Define cómo se ve el sistema y cómo se comporta<br>para quien lo usa. |

| Campo | Información |
| --- | --- |
| Nombre del proyecto | Inventario E35 |
| Equipo | Equipo N° 1 |
| Fecha | 16/11/2026 |
| Versión del documento | 0.3 |
| Stakeholder | Caterine Parreño |

## Página 2

### propuesta (Inventario 35).

### ¿Qué problema general busca abordar el proyecto?

### El inventario llevado actualmente de forma manual presenta limitaciones operativas; la

### persona encargada experimenta complicaciones frecuentes al momento de ordenar y

### reponer los productos, lo que genera desabastecimiento, duplicación de pedidos y

### descuadres diarios en caja.

### 2.2 Contexto

### Describir el entorno en el que se presenta el problema.

### Considerar:

### Organización o contexto.

### Personas involucradas.

### Proceso actual conocido.

### Situación que motivó la propuesta.

### Información disponible hasta el momento.

### Descripción:

### La licorería E35 opera las 24 horas del día, los 7 días de la semana (24/7) y lleva un

### inventario manual que resulta cansado y confuso. Tras las entrevistas 1 y 2 se propuso y

### validó una aplicación web para reemplazar el registro manual. En la tercera entrevista se

### resolvieron las preguntas pendientes sobre descuentos, caja, devoluciones, gastos y pagos,

### y se presentó una primera versión del sistema, sobre la cual la representante del negocio

### señaló los módulos que faltan.

### 2.3 Situación actual conocida

### ¿Qué conoce actualmente el equipo sobre el problema?

| Aspecto | Información conocida | Fuente |
| --- | --- | --- |
| Proceso actual | Inventario manual. El local atei nde 24/7, usa<br>principalmente teléfono móvil y portátli, y<br>requiere internet estable. El cuadre de caja se<br>realiza contando el dinero; los faltantes se<br>descuentan al vendedor de turno y se hacen<br>inventarios periódicos. | Entrevistas 1, 2 y 3 |

## Página 3

### 3. Objetivo de la elicitación

### 3.1 Objetivo general

### Resolver las preguntas pendientes de la Versión 0.2 sobre la operación de caja, ventas y

### devoluciones, y recoger observaciones de la representante del negocio sobre la primera

### versión del sistema Inventario 35.

### Objetivo del equipo:

### Desarrollar una plataforma web disponible 24/7 que permita el control del inventario,

### ventas, compras, gastos de caja y reportes de la licorería E35.

### 3.2 Objetivos específicos

### La elicitación deberá permitir:

### 1. Definir las reglas de descuentos, apertura y cierre de caja en operación 24/7, fondo

### inicial y diferencias de caja.

### 2. Precisar el flujo de devoluciones de clientes, gastos de caja, pagos divididos y cálculo

### del vuelto.

| Aspecto | Información conocida | Fuente |
| --- | --- | --- |
| Actores<br>involucrados | Caterine Parreño (Administradora), María<br>Parreño (Atención al cliente), Alex Mora<br>(Stakeholder). En el sistema: administrador,<br>vendedores y un contador con los mismos<br>permisos del administrador. | Entrevistas 1, 2 y 3 |
| Problema<br>observado | Inventario manual confuso, omisión de<br>pedidos, gastos mezclados con la caja diaria y<br>necesidad de conservar el historial sin borrar<br>registros. | Entrevistas 1, 2 y 3 |
| Consecuencias | Desabastecimiento, pérdida de ventas,<br>duplicación de compras y descuadres en el<br>cierre de caja. | Entrevistas 1 y 2 |
| Información<br>disponible | Base de productos entregada en PDF (128<br>productos; 125 cargados en la versión<br>presentada del sistema). La representante<br>dispone de los datos de sus proveedores. | Entrevista 3 |

## Página 4

### 3. Validar los módulos presentados e identificar los que faltan, así como los permisos

### por rol.

### 4. Alcance de la elicitación

### 4.1 Temas que se investigarán

### 4.2 Temas fuera del alcance inicial

### Indicar qué aspectos no serán investigados en esta interacción.

| Tema | ¿Qué queremos conocer? |
| --- | --- |
| Proceso actual | ¿Cómo se realiza actualmente? Apertura y cierre de caja, cuadre por<br>denominaciones, registro de gastos y devoluciones. |
| Actores | ¿Quién partci ipa? Administrador, vendedores, contador, clientes y<br>proveedores. |
| Información | ¿Qué datos se utliizan? Billetes y monedas, fondo inicial, motvi os de<br>devolución, gastos, datos de clientes y proveedores, facturas de<br>compra y últmi o precio de costo. |
| Problemas | ¿Qué dificultades existen? Sobrantes y faltantes, ventas de<br>madrugada que cruzan de día y atención de varios clientes a la vez. |
| Necesidades | ¿Qué debería mejorar? Interfaz ágil, cálculo del vuelto, pagos<br>divididos, módulos de contactos, gastos, compras, ajustes,<br>movimientos, usuarios y reportes. |
| Reglas | ¿Qué condiciones deben cumplirse? No borrar registros, control de<br>precios por el administrador, facturación electrónica y costo según la<br>últmi a compra. |
| Excepciones | ¿Qué ocurre cuando algo sale mal? Devoluciones, roturas, productos<br>dañados y descuadres de caja. |
| Restricciones | ¿Qué limitaciones existen? Normatvi a de protección de datos y<br>obligaciones tributarias con el SRI. |

| Tema | Motivo |
| --- | --- |
| Venta online /<br>Comercio electrónico | El sistema está diseñado para controlar el inventario, las ventas<br>presenciales y la caja de la licorería E35. |

## Página 5

### 5. Stakeholder

### 5.1 Identificación

### En la Entrevista 3 participó como entrevistada Caterine Parreño.

### 5.2 Información que se espera obtener del stakeholder

### El equipo considera que el stakeholder puede proporcionar información relacionada con:

### Reglas de descuentos y autorizaciones.

### Apertura, cierre y cuadre de caja.

### Devoluciones de clientes y ajustes de inventario.

### Gastos de caja, pagos divididos y vuelto.

### Módulos faltantes, roles y permisos.

### Facturación electrónica, clientes y proveedores.

### Forma de calcular el costo de los productos.

| Tema | Motivo |
| --- | --- |
| Integración<br>automátci a con<br>sistema de<br>proveedores<br>externos | Requiere coordinación técnica avanzada e infraestructura<br>externa. |
| Integración directa<br>con el SRI en esta<br>etapa | Requiere análisis técnico y validación específica sobre<br>facturación electrónica y notas de crédito. |
| Estados financieros | El sistema abarca la gestói n operatvi a; los estados financieros<br>contables quedan para etapas futuras. |

| Nombre | Rol | Organización | Relación con el<br>proceso | Nivel de<br>conocimiento |
| --- | --- | --- | --- | --- |
| Caterine<br>Parreño | Administradora de<br>la licorería | Licorería | Administración | Alto |
| María<br>Parreño | Personal | Licorería | Atención al cliente | Alto |
| Alex Mora | Personal | Licorería | Stakeholder | Medio |

## Página 6

### 6. Técnica de elicitación

### 6.1 Técnica seleccionada

### Técnica principal: Entrevista

### La entrevista permite una interacción directa con el stakeholder y esto facilita:

### Profundizar: resolver las preguntas pendientes de la versión anterior.

### Aclaración en tiempo real: repreguntar sobre reglas como el cierre de caja o el

### último costo.

### Comprensión de expectativas: recibir observaciones directas sobre el sistema

### presentado.

### 6.2 Técnicas complementarias

### ☐Observación.

### ☐Cuestionario.

### ✓Análisis documental.

### ☐Brainstorming.

### ☐Workshop.

### ✓Prototipado.

### ✓Otra: Entrevista semiestructurada.

### Justificación:

### Análisis documental: se utilizó la base de productos entregada en PDF por la

### representante del negocio.

### Prototipado: se presentó en pantalla la primera versión del sistema para detectar

### módulos faltantes.

### Entrevista semiestructurada: se siguieron las preguntas pendientes de la Versión

### 0.2, con repreguntas según las respuestas.

### 7. Plan de la entrevista

| Elemento | Planifci ación |
| --- | --- |
| Fecha | 16/11/2026 |
| Hora | 20:00 - 21:00 |
| Duración | 60 minutos |
| Modalidad | Virtual |
| Entrevistado | Caterine Parreño |

## Página 7

### 8. Roles durante la entrevista

### Definir qué integrante será responsable de cada actividad.

### Nota: los roles pueden combinarse cuando sea necesario.

### 9. Estructura de la entrevista

### La entrevista se organizó en las siguientes etapas:

### 9.1 Introducción

### Saludo y presentación (entrevista virtual):

### Equipo entrevistador: saludo e inicio de las preguntas pendientes sobre descuentos, caja,

### devoluciones, gastos y pagos.

### Caterine Parreño (Representante del negocio): confirmación de su participación y

### respuesta a cada pregunta.

| Elemento | Planifci ación |
| --- | --- |
| Entrevistadores | Paula Camacho (Moderadora), Gabriel<br>Guambo |
| Responsable de dirigir | Paula Camacho |
| Responsable de registrar | Misael Quishpe |
| Responsable de controlar tei mpo | Naomi Vallejo |

| Responsabilidad | Integrante |
| --- | --- |
| Dirigir la entrevista | Paula Camacho |
| Realizar preguntas | Gabriel Guambo (principal), Paula<br>Camacho |
| Tomar notas | Misael Quishpe |
| Controlar el tei mpo | Naomi Vallejo |
| Registrar información importante | Naomi Vallejo, Katherine Santamaría |
| Observar y detectar temas pendientes | Doménica Viscarra |

## Página 8

### 9.2 Comprensión del contexto

### Investigar:

### ¿Se manejan descuentos o promociones y quién puede aplicarlos?

### Se aplican muy pocos. La representante considera que el vendedor no debe modificar

### precios ni aplicar descuentos; solo en casos especiales el administrador podría hacerlo con

### sus permisos.

### ¿Cómo se maneja la apertura y el cierre de caja?

### Como las ventas continúan en la noche y la madrugada, el cierre no sigue un día calendario.

### La administradora cierra la caja contabilizando lo vendido hasta ese momento; la siguiente

### venta pasa automáticamente a la nueva caja.

### ¿Se exige un fondo de caja inicial?

### El fondo inicial es fijo, pero también se puede trabajar con fondo cero. El sistema debe

### permitir ambas opciones.

### ¿Qué pasos son obligatorios antes de la primera venta?

### Ninguno: tras el cierre anterior, el vendedor empieza a vender y el sistema abre la nueva

### caja automáticamente.

### 9.3 Identificación de problemas

### Investigar:

### ¿Qué ocurre cuando la caja no cuadra?

### El sistema muestra el sobrante o faltante. El faltante se descuenta al vendedor de turno y el

### sobrante se registra. Luego se revisa con inventarios periódicos qué producto sobra o falta.

### ¿Cuál es la parte más lenta o propensa a errores del cierre?

### La representante indicó que no tiene inconvenientes con el cierre. Lo importante es que la

### venta sea muy intuitiva, porque llegan varios clientes y el vendedor debe elegir el producto

### sin demorarse.

## Página 9

### 9.4 Identificación de necesidades

### Investigar:

### ¿Cómo se gestionan las diferencias al cuadrar la caja?

### Con casillas para ingresar la cantidad de billetes de cada denominación (20, 10, 5 y 1 dólar)

### y de monedas; el sistema calcula automáticamente si hay sobrante o faltante y lo registra al

### cerrar.

### ¿Cómo se registran los retiros de dinero de caja?

### En un módulo de gastos, con el detalle de si es consumo interno o pago a proveedores con

### dinero de la caja.

### ¿Cómo se registra un pago dividido y el vuelto?

### El sistema debe permitir dividir el pago entre efectivo, transferencia o tarjeta. Además, el

### vendedor ingresa el dinero recibido y el sistema calcula el cambio a entregar.

### ¿Qué módulos faltan en el sistema presentado?

### Los módulos presentados fueron administración, inventario, venta, cajas y reportes. La

### representante indicó lo siguiente:

| Módulo | Lo que debe permitir |
| --- | --- |
| Contactos (clientes y<br>proveedores) | Registrar y editar cédula o identfi icación, dirección, teléfono y<br>correo electrónico. |
| Caja y gastos | Registro de gastos y cuadro de caja con fondo inicial (si existe) y<br>casillas para billetes y monedas. |
| Reportes | Descarga en PDF y Excel de productos, proveedores, clientes y<br>cuadros de caja. |
| Inventario | Ingreso de productos y consulta de los movimientos de cada<br>uno (ingresos, ventas). |
| Ajustes de inventario | Ajustes manuales por pérdida, rotura o devolución de un<br>cliente. |
| Compras | Seleccionar el proveedor e ingresar productos, cantdi ad y<br>precio; mostrar automátci amente el últmi o precio de compra. |
| Administración | Crear usuarios y configurar los permisos de cada uno. |

## Página 10

### 9.5 Excepciones y reglas

### Investigar:

### ¿Qué ocurre si un cliente devuelve o cambia un producto?

### No se borra ningún registro. Se usa un módulo de devoluciones, con un motivo autorizado

### por el administrador (por ejemplo, producto dañado o roto), y la mercadería vuelve a

### ingresar al inventario.

### ¿Qué roles y permisos se manejan?

### Administrador y vendedor. El administrador puede editar productos, proveedores y

### clientes; el vendedor tiene capacidades distintas y limitadas. El contador tiene los mismos

### permisos que el administrador y revisa las facturas.

### ¿Qué regla de costo se aplica?

### Se usa el último precio de compra, no el promedio ponderado. La cerveza tiene alta

### rotación, se compra casi a diario y su precio sube o baja; por ejemplo, de $2,50 a $2,60, o

### de $2,50 a $2,00 por una rebaja decretada. El precio de venta sigue al último costo.

### ¿Cómo se manejan la facturación y los datos de clientes y proveedores?

### El negocio emite facturas electrónicas (no notas de venta) y declara mensualmente. Se

### registran solo los datos que el cliente proporciona, para enviarle la factura a su correo. Se

### deben poder crear y editar clientes y proveedores, porque hay proveedores nuevos y datos

### que cambian.

### 9.6 Cierre

### Resumir lo entendido:

### El vendedor no aplica descuentos; la caja se cierra sin depender del día calendario y con

### fondo fijo o cero; el cuadre se hace por denominaciones; los faltantes los asume el

### vendedor de turno; las devoluciones requieren motivo y autorización; los gastos tienen su

## Página 11

### propio módulo; se admiten pagos divididos con cálculo de vuelto; y el costo se toma de la

### última compra.

### Confirmar información importante:

### La representante confirmó que dispone de los datos completos de sus proveedores.

### Compromisos acordados:

### El equipo enviará una grabación del sistema para que la representante la revise con calma y

### envíe observaciones sobre lo que se debe agregar o quitar.

### Identificar temas que deberán investigarse posteriormente:

### Proveedores y pedidos, compras a crédito, identificación y precios de productos, fechas de

### vencimiento, contenido de los reportes, facturación electrónica, rol del contador y

### validación de los diagramas de proceso (ver Sección 15).

### 10. Banco de preguntas

### 10.1 Contexto

### 10.2 Problemas

| ID | Pregunta | Objetivo |
| --- | --- | --- |
| P-01 | ¿Se manejan descuentos o promociones aplicables al<br>momento del cobro y quién tei ne autorización para<br>aplicarlos? | Definir reglas de precios |
| P-02 | ¿Cómo se maneja la apertura y el cierre de caja? | Comprender la operación<br>24/7 |
| P-03 | ¿Se exige un fondo de caja inicial fijo o variable por<br>turno? | Definir el fondo inicial |

| ID | Pregunta | Objetivo |
| --- | --- | --- |
| P-04 | ¿Qué pasa cuando el cierre de caja no cuadra?<br>¿Cómo se investgi a, quién asume y cómo se registra<br>la diferencia? | Trazar descuadres |
| P-05 | ¿Cuál es la parte más lenta o propensa a errores al<br>hacer el cierre de caja? | Detectar cuellos de<br>botella |

## Página 12

### 10.3 Necesidades

### 10.4 Proceso y comportamiento

### 10.5 Reglas y restricciones

### 10.6 Preguntas de profundización

### Estas preguntas se utilizaron cuando una respuesta requirió mayor detalle:

### ¿Hay ocasiones específicas en las que aplican descuentos, por ejemplo a clientes o

### empresas?

### ¿Hay contador en algún momento?

### ¿Puede explicar con un ejemplo el manejo del último precio frente al precio

### promedio?

### ¿Cuenta con los datos completos de los proveedores?

| ID | Pregunta | Objetivo |
| --- | --- | --- |
| P-06 | ¿Cómo se gestoi nan los faltantes o sobrantes al<br>cuadrar la caja? | Definir el conteo de caja |
| P-07 | ¿Se hacen retri os de dinero de la caja durante el día y<br>cómo se anota esa salida? | Definir el módulo de<br>gastos |

| ID | Pregunta | Objetivo |
| --- | --- | --- |
| P-08 | ¿Qué pasos previos son obligatorios antes de la<br>primera venta del día? | Definir el inicio de la<br>jornada |
| P-09 | ¿Cómo se registra un pago parte en efectvi o y parte<br>en transferencia? | Definir pagos divididos |

| ID | Pregunta | Objetivo |
| --- | --- | --- |
| P-10 | Si un cliente devuelve o cambia un producto, ¿cómo<br>se ajusta el dinero y cómo se avisa al inventario si<br>vuelve disponible o está dañado? | Definir devoluciones de<br>clientes |

## Página 13

### 11. Buenas prácticas consideradas

### 12. Riesgos durante la elicitación

### Identificar posibles dificultades.

| Buena práctica | ¿Cómo la aplicaremos? |
| --- | --- |
| Utliizar preguntas<br>abiertas | Preguntar cómo se realiza cada proceso de caja y venta. |
| No asumir<br>información | Confirmar roles, permisos y forma de calcular costos. |
| Escuchar actvi amente | Permitri que la representante explique casos como el precio de<br>la cerveza. |
| Solicitar ejemplos | Pedir un ejemplo concreto cuando una regla no quede clara. |
| Realizar preguntas de<br>seguimiento | Repreguntar sobre descuentos, contador y últmi o costo. |
| Evitar imponer<br>soluciones | Permitri que la representante indique qué agregar o quitar del<br>sistema. |
| Confirmar<br>información | Repetri y validar las respuestas clave. |
| Registrar información | Tomar apuntes completos durante toda la entrevista virtual. |
| Mantener neutralidad | Consultar preferencias sin sesgar la respuesta. |

| Riesgo | Consecuencia | Acción preventiva |
| --- | --- | --- |
| Problemas de<br>conexión en la<br>entrevista virtual | Se pierden<br>explicaciones o la<br>demostración se<br>interrumpe | Probar la conexión antes y enviar una<br>grabación del sistema |
| Información<br>incompleta del<br>stakeholder | Requerimientos<br>ambiguos | Realizar preguntas de profundización |
| El equipo asume una<br>solución | Requerimientos<br>sesgados | Validar cada propuesta y aceptar<br>correcciones |

## Página 14

### 13. Criterios para finalizar la entrevista

### La entrevista no necesariamente termina cuando se acaban las preguntas.

### Antes de finalizar, el equipo deberá verificar:

### ✓Comprendemos el problema principal.

### ✓Identificamos los actores principales.

### ✓Comprendemos el proceso actual.

### ✓Identificamos las principales dificultades.

### ✓Identificamos necesidades.

### ✓Identificamos reglas de negocio relevantes.

### ✓Identificamos restricciones conocidas.

### ✓Investigamos situaciones excepcionales.

### ✓Registramos información que requiere aclaración.

### ✓Confirmamos con el stakeholder los puntos principales.

### 14. Preparación para el análisis posterior

### Después de la entrevista, la información será organizada en una nueva versión del

### documento.

### El equipo deberá transformar progresivamente:

| Riesgo | Consecuencia | Acción preventiva |
| --- | --- | --- |
| Pregunta que no se<br>comprende | Respuestas<br>imprecisas | Reformular la pregunta con palabras<br>sencillas |
| Falta de tei mpo | Temas sin investgi ar | Priorizar preguntas y registrar<br>pendientes |
| Se pierde información | Información no<br>trazable | Asignar responsable de<br>documentación |

## Página 15

### Información obtenida

### ↓

### Problemas identificados

### ↓

### Necesidades

### ↓

### Requerimientos

### ↓

### Validación

### ↓

### Priorización

### 15. Preguntas pendientes antes de la entrevista

### Registrar aspectos que el equipo considera importantes pero que todavía necesita

### investigar en la próxima entrevista (Entrevista 4).

| ID | Tema | Pregunta | Motivo |
| --- | --- | --- | --- |
| PND-01 | Datos de<br>proveedores | ¿Dispone de los datos completos<br>de los proveedores y puede<br>compartri los en un documento? | Cargar la información<br>inicial del módulo de<br>contactos. |
| PND-02 | Proveedores<br>por producto | ¿Un mismo producto lo surten<br>varios proveedores o cada uno<br>tei ne un proveedor exclusivo? | Definir la relación entre<br>productos y<br>proveedores. |
| PND-03 | Pedidos | ¿Cómo realiza actualmente los<br>pedidos (WhatsApp, llamada,<br>correo)? | Conocer el proceso<br>previo a la compra. |
| PND-04 | Ingreso de<br>mercadería | ¿Qué información necesita<br>registrar cuando llega mercadería<br>nueva? | Definir los campos del<br>módulo de compras. |
| PND-05 | Crédito con<br>proveedores | ¿Maneja crédito con algún<br>proveedor? | Definir las formas de<br>pago de las compras. |

## Página 16

| ID | Tema | Pregunta | Motivo |
| --- | --- | --- | --- |
| PND-06 | Identfi icación<br>de productos | ¿Con qué datos se identfi ica cada<br>producto (código interno, código<br>de barras, nombre, marca, sabor),<br>tanto en bebidas como en<br>productos pequeños? | Definir la búsqueda y el<br>registro del catálogo. |
| PND-07 | Unidades de<br>inventario | Cuando compra por jabas, cajas o<br>pacas, ¿el sistema debe sumar al<br>inventario por unidades o por<br>cajas? | Definir la unidad de<br>control del stock. |
| PND-08 | Precios de<br>venta | ¿Un producto tei ne un único<br>precio de venta o cambia según la<br>cantdi ad (por mayor o por paca)? | Definir la estructura de<br>precios. |
| PND-09 | Fechas de<br>vencimiento | ¿Necesita registrar fechas de<br>vencimiento de snacks y bebidas<br>para recibir alertas? | Evaluar alertas de<br>caducidad. |
| PND-10 | Reportes | ¿Qué información es la más<br>importante en cada reporte y qué<br>debe incluir el reporte de<br>productos? | Definir el contenido de<br>los reportes. |
| PND-11 | Reportes de<br>contactos | ¿Necesita reportes de clientes y<br>proveedores? ¿Qué información<br>deben tener? | Definir esos reportes. |
| PND-12 | Facturación y<br>cuadro de caja | ¿Puede compartri un ejemplo de<br>cómo lleva la facturación<br>electrónica, el cuadro de caja en<br>Excel y las declaraciones? | Entender el proceso<br>actual frente al SRI. |
| PND-13 | Rol de<br>contador | ¿Qué permisos debe tener el<br>contador y en qué se diferencia<br>del administrador? ¿Necesita<br>ingresar al sistema? | En la Entrevista 3 se<br>indicó que tei ne los<br>mismos permisos del<br>administrador. |

## Página 17

### 16. Checklist final del documento v0.3

### Antes de realizar la siguiente entrevista, comprobar:

### ✓El problema inicial está descrito.

### ✓El objetivo de la entrevista está definido.

### ✓El stakeholder está identificado.

### ✓Los temas que se investigarán están definidos.

### ✓La técnica de elicitación está justificada.

### ✓Los roles están asignados.

### ✓Existe un banco de preguntas.

### ✓Las preguntas están organizadas por temas.

### ✓Existen preguntas de profundización.

### ✓Se consideraron excepciones.

### ✓Se identificaron buenas prácticas.

### ✓Se identificaron posibles riesgos.

### ✓Se definieron preguntas pendientes.

### ☐El documento fue revisado por otro equipo.

### 17. Estado del documento

### Versión: 0.3

### Estado: Resultados de la elicitación (Entrevista 3).

### Importante:

### Este documento consolida la planificación y los hallazgos obtenidos durante la Entrevista 3,

### manteniendo la estructura base de elicitación sin detallar aún la especificación definitiva de

### requerimientos.

### Las preguntas pendientes registradas en la Sección 15 servirán como base para la siguiente

### interacción con el stakeholder (Entrevista 4).

| ID | Tema | Pregunta | Motivo |
| --- | --- | --- | --- |
| PND-14 | Diagramas de<br>proceso | ¿Los diagramas de proceso de<br>cada módulo reflejan el<br>funcionamiento esperado o<br>requieren cambios? | Validar los flujos antes<br>de especificar<br>requerimientos. |
