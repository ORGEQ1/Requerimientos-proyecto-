# Documento_de_elicitación_Versión_0.2

## Página 1

### DOCUMENTO DE ELICITACIÓN DE REQUERIMIENTOS

### Versión 0.2 — Planificación y Validación de la Elicitación

### 1. Información general del proyecto

### 1.1 Integrantes y roles

| Campo | Información |
| --- | --- |
| Nombre del proyecto | Inventario E35 |
| Equipo | Equipo N° 1 |
| Fecha | 03/11/2026 |
| Versión del documento | 0.2 |
| Stakeholder | Caterine Parreño / Alex Mora |

| Integrante | Rol dentro del<br>equipo | Responsabilidad durante la elicitación |
| --- | --- | --- |
| Gabriel<br>Guambo | SCRUM Master | Planifica el trabajo, gestoi na el flujo del equipo y<br>mantei ne informado al cliente o a los<br>stakeholders. |
| Naomi Vallejo | Tester / Product<br>Owner | Revisa que el sistema funcione correctamente y<br>sin errores antes de llegar al cliente. |
| Katherine<br>Santamaría | Backend | Desarrolla la lógica del sistema y la gestói n de los<br>datos. |
| Paula Camacho | Frontend | Construye la parte visible del sistema, con la que<br>interactúa la persona usuaria. |
| Misael<br>Quishpe | Full Stack | Cubre tanto frontend como backend, aportando<br>flexibilidad al equipo. |
| Doménica<br>Viscarra | Diseñadora<br>UX/UI | Define cómo se ve el sistema y cómo se comporta<br>para quien lo usa. |

## Página 2

### 2. Contexto del proyecto

### 2.1 Descripción inicial

### Conocer el proceso existente de inventario de la licorería E35; validar la propuesta de

### solución web (Inventario 35) y profundizar en las necesidades, reglas y restricciones

### presentes en el negocio que limitan las ventas diarias y el manejo de productos.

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

### inventario manual que resulta cansado y confuso, donde se llega a omitir el pedido de

### productos necesarios para el stock y se dificulta el cuadre diario de caja. Tras la primera

### entrevista se propuso una aplicación web para reemplazar el registro manual, la cual fue

### sometida a validación en una segunda entrevista con las representantes del negocio.

## Página 3

### 2.3 Situación actual conocida

### ¿Qué conoce actualmente el equipo sobre el problema?

| Aspecto | Información conocida | Fuente |
| --- | --- | --- |
| Proceso actual | En la licorería E35 se lleva a cabo un<br>inventario manual para gestoi nar el stock y el<br>control de entrada/salida de productos. El<br>local atei nde 24/7, cuenta con conexión a<br>internet fija y estable (sin operación ofiflne<br>debido al alto uso de transferencias) y utli iza<br>principalmente teléfono móvil<br>complementado con portátli . | Entrevistas 1 y 2<br>realizadas a<br>Caterine Parreño y<br>María Parreño |
| Actores<br>involucrados | Caterine Parreño (Administradora del<br>negocio), María Parreño (Atención al cliente),<br>Alex Mora (Stakeholder). Para el sistema se<br>consideran 4 usuarios: 1 administrador con<br>acceso total y 3 vendedores con acceso de<br>visualización y facturación. | Entrevistas 1 y 2<br>con Stakeholders<br>de la Licorería E35 |
| Problema<br>observado | El inventario manual resulta confuso, omite<br>pedidos necesarios y mezcla gastos operatvi os<br>menores (fundas, vasos, artcí ulos de limpieza)<br>con la caja diaria; además, se requiere<br>conservar historial completo de productos sin<br>eliminarlos. | Observación y<br>validación realizada<br>en las entrevistas |
| Consecuencias | Desabastecimiento de productos clave,<br>pérdida de ventas diarias, duplicación de<br>compras y descuadres en el cierre de caja<br>diario. | Entrevista realizada<br>al personal y<br>administradora de<br>la licorería E35 |
| Soluciones<br>actuales | El personal comunica verbalmente o por<br>mensajes de texto la falta de producto. Se<br>validó una propuesta de página web<br>(Inventario 35) con reportes diarios en PDF y<br>Excel, alertas de stock mínimo y control por<br>método de pago (efectvi o, tarjeta de crédito y<br>transferencia). | Respuestas<br>obtenidas<br>mediante la<br>Entrevista 2 |

## Página 4

### 3. Objetivo de la elicitación

### 3.1 Objetivo general

### Validar la propuesta de solución web (Inventario 35) con las representantes del negocio,

### precisando las reglas operativas, excepciones, roles de acceso y restricciones reales del

### sistema actual mediante una entrevista estructurada de validación.

### Objetivo del equipo:

### Desarrollar una plataforma web disponible 24/7 que permita el control del inventario,

### ventas, gastos de caja y reportes diarios de la licorería E35.

### 3.2 Objetivos específicos

### La elicitación deberá permitir:

### 1. Validar las capacidades propuestas para consulta, registro y modificación de

### productos, categorías obligatorias, alertas de stock mínimo e ingresos por factura

### y toma física inicial manual.

### 2. Precisar las reglas de negocio sobre historial de productos (no eliminación),

### devoluciones a proveedores con nota de crédito, anulación de ventas ante el SRI

### y separación entre gastos de caja e inventario.

### 3. Confirmar los métodos de pago aceptados (efectivo, tarjeta de crédito y

### transferencia), los perfiles de acceso (1 administrador y 3 vendedores), la

### frecuencia diaria de reportes (PDF y Excel) y los dispositivos utilizados.

### 4. Alcance de la elicitación

### 4.1 Temas que se investigarán

| Tema | ¿Qué queremos conocer? |
| --- | --- |
| Proceso<br>actual | ¿Cómo se realiza actualmente? Reemplazo del registro manual en<br>cuadernos y hojas por una plataforma web; ingreso de mercadería<br>mediante factura de proveedores e ingreso manual para toma física<br>inicial. |
| Actores | ¿Quién partci ipa? 4 usuarios en total: 1 administrador (acceso<br>completo a todos los módulos) y 3 vendedores (acceso de<br>visualización y facturación/ventas), además de los proveedores. |

## Página 5

### 4.2 Temas fuera del alcance inicial

### Indicar qué aspectos no serán investigados en esta interacción.

| Tema | ¿Qué queremos conocer? |
| --- | --- |
| Información | ¿Qué datos se utli izan? Nombre, código, categoría obligatoria, precio<br>de compra, precio de venta, stock mínimo, métodos de pago (efectvi o,<br>tarjeta de crédito y transferencia), notas de crédito y gastos de caja. |
| Problemas | ¿Qué dificultades existen? Pérdida de tei mpo en conteos manuales,<br>falta de alertas de stock mínimo, necesidad de conservar historial<br>completo sin eliminar productos, separación de gastos menores de<br>caja y restricciones del SRI al anular facturas. |
| Necesidades | ¿Qué debería mejorar? Reportes diarios de cierre de caja e inventario<br>en PDF y Excel (XLS), pantalla de inicio con gráficas de ventas diarias,<br>alertas visuales de stock mínimo, búsqueda por<br>nombre/código/categoría y notfi icaciones de confirmación. |
| Reglas | ¿Qué condiciones deben cumplirse? Operación 24/7; no eliminar<br>productos de la base para preservar su historial; devoluciones a<br>proveedor solo con nota de crédito física; ventas anuladas devuelven<br>stock sin sumarse a reportes (respetando reglas del SRI); gastos<br>operatvi os van a caja y no al inventario. |
| Excepciones | ¿Qué ocurre cuando algo sale mal? Bajas de inventario por pérdida,<br>rotura o deterioro con desglose en reportes; manejo de anulaciones<br>frente a notas de crédito según el SRI; toma física inicial manual. |
| Restricciones | ¿Qué limitaciones existen? Uso principal en teléfono móvil y<br>complementario en portátli ; dependencia de conexión a internet fija y<br>estable (sin modo ofiflne por pagos con transferencia); gestói n<br>tributaria con el SRI pendiente de profundizar. |

| Tema | Motivo |
| --- | --- |
| Venta online / Comercio<br>electrónico | El sistema está diseñado con el fin de controlar el<br>inventario, ventas presenciales y caja de la licorería E35. |

## Página 6

### 5. Stakeholder

### 5.1 Identificación

### 5.2 Información que se espera obtener del stakeholder

### El equipo considera que el stakeholder puede proporcionar información relacionada

### con:

### Proceso actual y validación de la propuesta web.

### Problemas y cuellos de botella operativos.

### Necesidades de reportes, gráficas y alertas.

### Actores, roles y permisos de acceso.

### Reglas de negocio (historial, devoluciones, gastos de caja).

### Excepciones (bajas por pérdida/deterioro, anulaciones).

### Restricciones (conectividad, dispositivos, normativa SRI).

| Tema | Motivo |
| --- | --- |
| Integración automátci a<br>con sistema de<br>proveedores externos | Se requiere una coordinación técnica avanzada al igual<br>que una infraestructura externa. |
| Integración directa con<br>el SRI en esta etapa | Requiere análisis técnico y validación específica con otro<br>stakeholder sobre facturación electrónica y notas de<br>crédito. |
| Estados financieros | El sistema abarca la gestói n operatvi a del inventario,<br>entradas/salidas, gastos de caja, cierre diario y alertas de<br>stock, dejando los estados financieros contables para<br>etapas futuras. |

| Nombre | Rol | Organización | Relación con el<br>proceso | Nivel de<br>conocimiento |
| --- | --- | --- | --- | --- |
| Caterine<br>Parreño | Administradora de<br>la licorería | Licorería | Administración | Alto |
| María<br>Parreño | Personal | Licorería | Atención al<br>cliente | Alto |
| Alex Mora | Personal | Licorería | Stakeholder | Medio |

## Página 7

### Prioridades y expectativas de uso diario.

### 6. Técnica de elicitación

### 6.1 Técnica seleccionada

### Técnica principal: Entrevista

### La entrevista es una técnica ideal para el proyecto ya que permite una interacción

### directa con los Stakeholders y esto facilita:

### Profundizar: Validar con la administradora y el personal si las funcionalidades

### propuestas responden a la realidad diaria del negocio.

### Aclaración en tiempo real: Realizar preguntas de profundización sobre

### excepciones concretas (anulaciones, gastos de caja, toma física inicial y notas de

### crédito) para evitar ambigüedades.

### Comprensión de expectativas: Confirmar prioridades visuales, formatos de

### reporte, dispositivos de uso y permisos de cada rol.

### 6.2 Técnicas complementarias

### ✓ Observación.

### ☐ Cuestionario.

### ✓ Análisis documental.

### ☐ Brainstorming.

### ☐ Workshop.

### ☐ Prototipado.

### ✓ Otra: Entrevista semiestructurada de validación.

### Justificación:

### Observación: Permitió identificar la dinámica real de atención, la prioridad del

### uso desde teléfono móvil y la necesidad de una interfaz ágil con gráficas de

### ventas diarias al inicio.

### Análisis documental: Se confirmó el uso de facturas de proveedores para el

### ingreso de mercadería, facturas de gastos operativos del local y notas de crédito

### físicas para devoluciones, además del compromiso de entregar el listado

### completo de productos con sus stocks mínimos.

### Entrevista semiestructurada de validación: Se presentó de forma ordenada cada

### capacidad de la solución web propuesta y se formularon preguntas de

### seguimiento ante las aclaraciones de las entrevistadas sobre historial, SRI, gastos

### de caja y conectividad.

## Página 8

### 7. Plan de la entrevista

### 8. Roles durante la entrevista

### Definir qué integrante será responsable de cada actividad.

### Nota: los roles pueden combinarse cuando sea necesario.

### 9. Estructura de la entrevista

### La entrevista se organizará en las siguientes etapas:

### 9.1 Introducción

### Saludo y presentación (Diálogo entrevista virtual):

| Elemento | Planifci ación |
| --- | --- |
| Fecha | 03/11/2026 |
| Hora | 21:00 pm - 22:00 pm |
| Duración | 60 minutos |
| Modalidad | Virtual |
| Entrevistado | Caterine Parreño / María Parreño |
| Entrevistadores | Paula Camacho (Moderadora) |
| Responsable de dirigir | Paula Camacho |
| Responsable de registrar | Misael Quishpe |
| Responsable de controlar tei mpo | Naomi Vallejo |

| Responsabilidad | Integrante |
| --- | --- |
| Dirigir la entrevista | Paula Camacho |
| Realizar preguntas | Paula Camacho |
| Tomar notas | Misael Quishpe |
| Controlar el tei mpo | Naomi Vallejo |
| Registrar información importante | Naomi Vallejo, Katherine Santamaría |
| Observar y detectar temas pendientes | Doménica Viscarra, Gabriel Guambo |

## Página 9

### Paula Camacho (Moderadora — Equipo entrevistador): Presentación de la entrevista

### de validación para la solución web propuesta (Inventario 35), orientada a reemplazar el

### registro manual de inventario, optimizar el tiempo del personal y confirmar si las

### capacidades planteadas cubren las necesidades reales del negocio.

### Caterine Parreño y María Parreño (Representantes del negocio): Confirmación de

### disponibilidad y participación en la validación punto por punto.

### 9.2 Comprensión del contexto

### Investigar:

### ¿El negocio requiere disponibilidad continua del sistema?

### Sí, la licorería opera 24 horas al día, los 7 días de la semana (24/7), por lo que el

### sistema debe estar disponible de manera continua.

### ¿Qué dispositivos y conectividad utilizan para operar?

### El dispositivo más utilizado es el teléfono móvil, complementado con computadora

### portátil. Además, requieren una conexión a internet fija y estable en todo momento

### (sin modo offline), ya que un alto porcentaje de clientes paga mediante transferencia

### bancaria.

### ¿Cuántas personas tendrán acceso al sistema y con qué roles?

### Cuatro personas en total: 1 usuario administrador con acceso completo a todos los

### módulos (ingresos, edición, configuración y reportes) y 3 usuarios vendedores con

### acceso de visualización y facturación/ventas.

### 9.3 Identificación de problemas

### Investigar:

### ¿Qué problema surge si se permite eliminar productos sin movimientos?

### Las representantes rechazaron la eliminación de productos porque necesitan conservar

### un historial completo de todos los artículos, incluso si ya no se comercializan o no

### tienen movimiento.

### ¿Qué confusión existe respecto a los gastos operativos del local?

### Compras menores como fundas, vasos o materiales de limpieza cuentan con facturas de

### gastos que afectan a la caja diaria, pero no deben ingresar al inventario de mercadería.

### ¿Qué dificultad tributaria aparece al anular ventas?

## Página 10

### Ante el SRI, las facturas emitidas a consumidor final no pueden anularse directamente;

### únicamente proceden notas de crédito cuando existe un nombre y número de cédula

### registrados, lo cual requiere análisis específico en una siguiente sesión.

### 9.4 Identificación de necesidades

### Investigar:

### ¿Qué operaciones básicas de catálogo necesitan?

### Consultar productos, registrar nuevos productos (nombre, categoría, precio de compra

### y precio de venta), modificar datos y precios, crear categorías y asignar

### obligatoriamente una categoría a cada producto, además de buscar por nombre, código

### y categoría.

### ¿Cómo desean gestionar el stock mínimo y las alertas?

### Configurar el umbral de stock mínimo por cada producto y resaltar visualmente en la

### pantalla principal aquellos productos cuyo stock sea igual o menor al mínimo

### establecido, junto con notificaciones visuales de confirmación al completar registros.

### ¿Qué reportes, formatos y vista inicial prefieren?

### Generar reportes diarios de movimientos de inventario (incluyendo desglose de bajas

### por pérdida, rotura o deterioro) y cierre de caja diario en formatos PDF y Excel (XLS). Al

### ingresar al sistema, prefieren visualizar primero una pantalla de inicio con gráficas de

### ventas diarias antes del resto de la información.

### ¿Qué medios de pago y entradas de mercadería deben registrarse?

### Registrar ventas únicamente en efectivo, tarjeta de crédito y transferencia; registrar el

### ingreso de mercadería por factura de proveedores y contar con ingreso manual para la

### toma física inicial de productos.

### 9.5 Excepciones y reglas

### Investigar:

### ¿Qué ocurre al anular una venta o registrar bajas de inventario?

### Una venta anulada no se borra del sistema: permanece marcada como anulada,

### devuelve el stock al inventario y no se suma en los reportes (sujeto a las reglas del SRI

### sobre consumidor final y notas de crédito). Las pérdidas, roturas o deterioros deben

### registrarse como bajas de inventario con desglose en reportes.

### ¿Qué regla aplica para devoluciones a proveedores?

## Página 11

### Las devoluciones a proveedores se realizan únicamente mediante el documento físico

### de nota de crédito; no se puede devolver mercadería sin dicho respaldo.

### ¿Qué regla aplica para los gastos que no son de inventario?

### Los gastos operativos del local (fundas, vasos, materiales de limpieza) se registran como

### gastos de caja diaria y nunca como ingreso al inventario.

### 9.6 Cierre

### Resumir lo entendido:

### La licorería E35 opera 24/7, atiende con 4 usuarios (1 administrador y 3 vendedores),

### utiliza principalmente teléfono móvil y portátil con internet fijo y estable, y acepta

### pagos únicamente en efectivo, tarjeta de crédito y transferencia. Se validaron las

### capacidades de gestión de catálogo sin eliminación de productos, alertas de stock

### mínimo, ingreso por factura y toma física inicial, devoluciones con nota de crédito, bajas

### por deterioro/pérdida, gastos de caja separados del inventario, cierre de caja diario,

### gráficas iniciales de ventas diarias y exportación de reportes en PDF y Excel.

### Confirmar información importante:

### Las representantes del negocio confirmaron que facilitarán el detalle completo de su

### inventario actual junto con los stocks mínimos de cada producto para configurar las

### alertas del sistema.

### Preguntar si existe algún aspecto relevante que no haya sido tratado:

### Las entrevistadas indicaron no tener observaciones adicionales en la sesión y

### agradecieron al equipo entrevistador.

### Identificar temas que deberán investigarse posteriormente:

### Para la siguiente entrevista queda pendiente profundizar en la gestión de descuentos, el

### funcionamiento operativo de apertura y cierre de caja en horario 24/7 (madrugada), el

### manejo de faltantes o sobrantes, las devoluciones de clientes, los retiros de dinero de

### caja, los pagos divididos con cálculo de vuelto y el manejo de facturación electrónica,

### SRI y datos de clientes y proveedores.

## Página 12

### 10. Banco de preguntas

### 10.1 Contexto

### 10.2 Problemas

### 10.3 Necesidades

| ID | Pregunta | Objetivo |
| --- | --- | --- |
| P-01 | ¿Cuál es el dispositvi o que utli iza más:<br>computadora de escritorio, portátli es o<br>teléfono? | Identfi icar la plataforma<br>principal de uso |
| P-02 | ¿Cuentan con una buena conexión a internet<br>estable o hay situaciones en donde utli izarían el<br>sistema sin conexión? | Identfi icar restricciones y<br>necesidades de<br>conectvi idad |
| P-03 | ¿Cuántas personas en total tendrían acceso al<br>sistema y qué permisos requiere cada rol? | Identfi icar usuarios y<br>niveles de acceso |
| P-04 | ¿El negocio requiere que el sistema esté<br>disponible las 24 horas del día? | Confirmar horario operatvi o<br>y disponibilidad |

| ID | Pregunta | Objetivo |
| --- | --- | --- |
| P-05 | ¿Desea permitri la eliminación permanente de<br>productos que no registran transacciones ni<br>movimientos? | Validar la necesidad de<br>conservar historial<br>completo |
| P-06 | ¿Cómo se registran los gastos que no corresponden<br>a pedidos de proveedores, como compras de<br>insumos menores para el local? | Evitar confusión entre<br>gastos de caja e<br>inventario |

| ID | Pregunta | Objetivo |
| --- | --- | --- |
| P-07 | ¿El sistema debe permitri consultar, registrar y<br>modificar productos (incluyendo precio) y asignar<br>obligatoriamente una categoría? | Validar gestói n básica del<br>catálogo |
| P-08 | ¿En qué formato desea obtener el reporte de<br>movimientos del inventario (PDF o Excel/XLS)? | Definir formatos de<br>exportación |

## Página 13

### 10.4 Proceso y comportamiento

### 10.5 Reglas y restricciones

| ID | Pregunta | Objetivo |
| --- | --- | --- |
| P-09 | ¿Considera necesario generar el reporte de cierre<br>de caja e inventario de manera diaria, semanal o<br>mensual? | Definir periodicidad de<br>los reportes |
| P-10 | ¿Prefiere ver primero una pantalla de inicio con<br>resumen visual (gráficos y avisos) o una lista<br>completa de inventario? | Definir la vista principal<br>del sistema |
| P-11 | ¿Le gustaría resaltar visualmente en la pantalla<br>principal los productos en stock mínimo y recibir<br>notfi icaciones de confirmación? | Validar alertas visuales y<br>retroalimentación |

| ID | Pregunta | Objetivo |
| --- | --- | --- |
| P-12 | ¿El ingreso de mercadería se realizará por<br>factura de proveedores o también de manera<br>manual? | Definir flujos de entrada al<br>inventario |
| P-13 | ¿El sistema debe permitri registrar ventas y<br>mostrarlas por métodos de pago? ¿Cuáles<br>métodos utli izan? | Validar flujo de ventas y<br>medios de pago |
| P-14 | ¿Qué debe suceder en el sistema al anular una<br>venta respecto al stock y los reportes? | Comprender<br>comportamiento de<br>anulaciones |

| ID | Pregunta | Objetivo |
| --- | --- | --- |
| P-15 | ¿Cómo se realizan las devoluciones de productos a los<br>proveedores y qué documento se exige? | Identfi icar regla de<br>nota de crédito |
| P-16 | ¿Qué validaciones o restricciones existen frente al SRI<br>para la anulación de facturas y notas de crédito? | Identfi icar<br>restricciones<br>tributarias |

## Página 14

### 10.6 Preguntas de profundización

### Estas preguntas se utilizaron durante la validación cuando una respuesta requirió mayor

### detalle:

### ¿Se puede modificar el precio y los datos del producto o solo los datos del

### producto?

### ¿Al ingresar mercadería por factura de proveedores, también se requiere ingreso

### manual para la toma física inicial?

### ¿Los gastos de compras para el local (vasos, fundas, materiales de limpieza)

### ingresan al inventario o únicamente a la caja diaria?

### ¿Nos pueden compartir el registro de los artículos donde ya tengan claro su

### número mínimo para configurar las alertas del sistema?

### 11. Buenas prácticas consideradas

| ID | Pregunta | Objetivo |
| --- | --- | --- |
| P-17 | ¿Se debe incluir bajas de inventario por pérdida, rotura<br>o deterioro con desglose en reportes y credenciales de<br>inicio de sesión? | Validar reglas de<br>control y seguridad |

| Buena práctica | ¿Cómo la aplicaremos? |
| --- | --- |
| Utli izar preguntas<br>abiertas | Formular preguntas amplias sobre excepciones operatvi as<br>para obtener explicaciones detalladas. |
| No asumir<br>información | Confirmar formatos de reporte, dispositvi os de uso y métodos<br>de pago sin dar por sentadas las opciones. |
| Escuchar<br>actvi amente | Prestar atención sin interrumpir mientras las entrevistadas<br>explican reglas como el historial o el uso de notas de crédito. |
| Solicitar ejemplos | Pedir casos concretos, como los gastos menores de caja<br>(fundas, vasos) o la toma física inicial. |
| Realizar preguntas<br>de seguimiento | Usar repreguntas de profundización para aclarar dudas sobre<br>facturas, SRI y roles de usuario. |
| Investgi ar<br>excepciones | Averiguar qué ocurre ante anulaciones, devoluciones a<br>proveedores y bajas por pérdida o deterioro. |

## Página 15

### 12. Riesgos durante la elicitación

### Identificar posibles dificultades.

### 13. Criterios para finalizar la entrevista

### La entrevista no necesariamente termina cuando se acaban las preguntas.

### Antes de finalizar, el equipo deberá verificar:

### ✓ Comprendemos el problema principal.

| Buena práctica | ¿Cómo la aplicaremos? |
| --- | --- |
| Evitar imponer<br>soluciones | Permitri que la representante rechace propuestas (como la<br>eliminación de productos) y ajuste el alcance según su<br>necesidad real. |
| Confirmar<br>información | Repetri y validar las respuestas clave para evitar<br>malentendidos. |
| Registrar<br>información | Tomar apuntes completos durante toda la entrevista virtual. |
| Mantener<br>neutralidad | Consultar preferencias visuales y operatvi as sin sesgar la<br>elección de la entrevistada. |

| Riesgo | Consecuencia | Acción preventiva |
| --- | --- | --- |
| El stakeholder<br>proporciona información<br>incompleta | Requerimientos<br>ambiguos | Realizar preguntas de<br>profundización |
| El equipo asume una<br>solución | Requerimientos<br>sesgados | Validar cada propuesta y aceptar<br>correcciones del stakeholder |
| Falta de tei mpo | Temas sin investgi ar | Priorizar preguntas y registrar<br>temas pendientes para la<br>siguiente entrevista |
| Respuestas<br>contradictorias | Requerimientos<br>inconsistentes | Registrar y solicitar aclaración (ej.<br>horario de atención) |
| Se pierde información | Información no<br>trazable | Asignar responsable de<br>documentación |

## Página 16

### ✓ Identificamos los actores principales.

### ✓ Comprendemos el proceso actual.

### ✓ Identificamos las principales dificultades.

### ✓ Identificamos necesidades.

### ✓ Identificamos reglas de negocio relevantes.

### ✓ Identificamos restricciones conocidas.

### ✓ Investigamos situaciones excepcionales.

### ✓ Registramos información que requiere aclaración.

### ✓ Confirmamos con el stakeholder los puntos principales.

### 14. Preparación para el análisis posterior

### Después de la entrevista, la información será organizada en una nueva versión del

### documento.

### El equipo deberá transformar progresivamente:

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

## Página 17

### 15. Preguntas pendientes antes de la entrevista

### Registrar aspectos que el equipo considera importantes pero que todavía necesita

### investigar en la próxima entrevista (Entrevista 3).

| ID | Tema | Pregunta | Motivo |
| --- | --- | --- | --- |
| PND-01 | Descuentos y<br>promociones | ¿Se manejan descuentos o<br>promociones aplicables al<br>momento del cobro y quién<br>tei ne autorización para<br>aplicarlos? | Es necesario definir si el<br>vendedor puede<br>modificar precios o si<br>requiere autorización del<br>administrador. |
| PND-02 | Apertura y<br>cierre de caja<br>24/7 | ¿Cómo se maneja la apertura<br>y cierre de caja considerando<br>las ventas de madrugada y si<br>se exige un fondo inicial fijo o<br>variable por turno? | Al operar 24/7, el cierre<br>no sigue un horario<br>tradicional de un solo día<br>calendario. |
| PND-03 | Cuadre de caja<br>y diferencias | ¿Cómo se gestoi nan los<br>faltantes o sobrantes al<br>cuadrar la caja, cómo se<br>investgi a el error y quién<br>asume la diferencia? | Se requiere conocer el<br>proceso de conteo por<br>denominaciones y la<br>trazabilidad de<br>descuadres. |
| PND-04 | Devoluciones<br>de clientes | Si un cliente devuelve un<br>producto o realiza un cambio,<br>¿cómo se ajusta el dinero y<br>cómo se notfi ica al inventario<br>si vuelve disponible o<br>dañado? | En la Entrevista 2 solo se<br>abordaron devoluciones a<br>proveedores, quedando<br>pendiente el flujo con<br>clientes. |
| PND-05 | Retri os de<br>dinero de caja | ¿Se realizan retri os de dinero<br>de la caja durante la jornada<br>y cómo se registra esa salida<br>(consumo interno o pago a<br>proveedores)? | Se necesita precisar el<br>detalle que debe registrar<br>el módulo de gastos. |

## Página 18

### 16. Checklist final del documento v0.2

### Antes de realizar la siguiente entrevista, comprobar:

### ✓ El problema inicial está descrito.

### ✓ El objetivo de la entrevista está definido.

### ✓ El stakeholder está identificado.

### ✓ Los temas que se investigarán están definidos.

### ✓ La técnica de elicitación está justificada.

### ✓ Los roles están asignados.

### ✓ Existe un banco de preguntas.

### ✓ Las preguntas están organizadas por temas.

### ✓ Existen preguntas de profundización.

### ✓ Se consideraron excepciones.

### ✓ Se identificaron buenas prácticas.

### ✓ Se identificaron posibles riesgos.

### ✓ Se definieron preguntas pendientes.

### ✓ El documento fue revisado por otro equipo.

### 17. Estado del documento

### Versión: 0.2

### Estado: Validación de la elicitación (Entrevista 2).

| ID | Tema | Pregunta | Motivo |
| --- | --- | --- | --- |
| PND-06 | Flujo de venta y<br>pagos divididos | ¿Qué pasos previos son<br>obligatorios antes de la<br>primera venta del día, cómo<br>se registra un pago dividido<br>(efectvi o, transferencia,<br>tarjeta) y cómo se calcula el<br>vuelto? | En horas pico el vendedor<br>necesita agilidad sin<br>depender de cálculos<br>manuales externos. |
| PND-07 | Facturación, SRI<br>y protección de<br>datos | ¿Cómo se gestoi narán las<br>facturas electrónicas, notas<br>de crédito ante el SRI y el<br>registro de datos de clientes<br>y proveedores? | En la Entrevista 2 surgió<br>la restricción del SRI y es<br>necesario aclarar el flujo<br>de datos bajo la<br>normatvi a vigente. |

## Página 19

### Importante:

### Este documento consolida la planificación y los hallazgos obtenidos durante la

### Entrevista 2 de validación, manteniendo la estructura base de elicitación sin detallar aún

### la especificación definitiva de requerimientos.

### Las preguntas pendientes registradas en la Sección 15 servirán como base para la

### siguiente interacción con el stakeholder (Entrevista 3).
