# DOCUMENTO DE ELICITACIÓN DE REQUERIMIENTOS
**Versión 0.1 — Planificación de la Elicitación**

---

## 1. Información general del proyecto

| Campo | Información |
| :--- | :--- |
| **Nombre del proyecto** | Inventario E35 |
| **Equipo** | Equipo N° 1 |
| **Fecha** | 16/10/2026 |
| **Versión del documento** | 0.1 |
| **Stakeholder** | Caterine Parreño / Alex Mora |

### 1.1 Integrantes y roles

| Integrante | Rol dentro del equipo | Responsabilidad durante la elicitación |
| :--- | :--- | :--- |
| Gabriel Guambo | SCRUM Master | Planifica el trabajo, gestiona el flujo del equipo y mantiene informado al cliente o a los stakeholders. |
| Naomi Vallejo | Tester / Product Owner | Revisa que el sistema funcione correctamente y sin errores antes de llegar al cliente. |
| Katherine Santamaría | Backend | Desarrolla la lógica del sistema y la gestión de los datos. |
| Paula Camacho | Frontend | Construye la parte visible del sistema, con la que interactúa la persona usuaria. |
| Misael Quishpe | Full Stack | Cubre tanto frontend como backend, aportando flexibilidad al equipo. |
| Doménica Viscarra | Diseñadora UX/UI | Define cómo se ve el sistema y cómo se comporta para quien lo usa. |

---

## 2. Contexto del proyecto

### 2.1 Descripción inicial
Conocer el proceso existente de inventario de la licorería E35; las necesidades, reglas y restricciones presentes en el negocio que limitan las ventas diarias y el manejo de productos.

**¿Qué problema general busca abordar el proyecto?**
El inventario llevado actualmente presenta limitaciones operativas; la persona encargada experimenta complicaciones frecuentes al momento de ordenar y reponer los productos, lo que genera desabastecimiento.

### 2.2 Contexto
Describir el entorno en el que se presenta el problema.

**Considerar:**
* Organización o contexto.
* Personas involucradas.
* Proceso actual conocido.
* Situación que motivó la propuesta.
* Información disponible hasta el momento.

**Descripción:**
En la licorería E35 se lleva a cabo un inventario manual que resulta cansado y confuso, donde se llega a omitir el pedido de productos que son necesarios para el stock.

### 2.3 Situación actual conocida
¿Qué conoce actualmente el equipo sobre el problema?

| Aspecto | Información conocida | Fuente |
| :--- | :--- | :--- |
| **Proceso actual** | En la licorería E35 se lleva a cabo un inventario manual para gestionar el stock y el control de entrada/salida de productos con el propósito de reabastecer el producto. | Entrevista realizada a Caterine Parreño y María Parreño |
| **Actores involucrados** | Caterine Parreño (Administradora del negocio), María Parreño (Atención al cliente), Alex Mora (Stakeholder). | Entrevista hecha con Stakeholders de la Licorería E35 |
| **Problema observado** | El inventario manual resulta confuso y tiende a omitir el pedido de productos que son necesarios en el stock. | Observación realizada en el proceso de entrevista |
| **Consecuencias** | Desabastecimiento de productos clave y la pérdida de ventas diarias. | Entrevista realizada al personal y administradora de la licorería E35 |
| **Soluciones actuales** | El personal comunica verbalmente la falta de producto o se apoya en mensajes de texto. | Respuestas obtenidas mediante la entrevista |

---

## 3. Objetivo de la elicitación

### 3.1 Objetivo general
Comprender el proceso de inventario actual, las necesidades reales, además de las reglas y restricciones del negocio con una entrevista estructurada hacia el stakeholder para determinar las carencias del sistema actual.

**Objetivo del equipo:**
Desarrollar una plataforma que permita el control del inventario de la licorería E35.

### 3.2 Objetivos específicos
La elicitación deberá permitir:
1. Facilitar el acceso a los productos en stock y generar una alerta para los productos que están por acabarse.
2. Notificar a los dueños la falta de stock para evitar pérdidas en las ventas semanales.
3. Crear un inventario digital donde se registre la entrada y salida de productos.

---

## 4. Alcance de la elicitación

### 4.1 Temas que se investigarán

| Tema | ¿Qué queremos conocer? |
| :--- | :--- |
| **Proceso actual** | **¿Cómo se realiza actualmente?** Registro manual de entradas, salidas y conteos físicos de productos en cuadernos u hojas de cálculo sin automatización. |
| **Actores** | **¿Quién participa?** Dueña del local, su ayudante y los proveedores. |
| **Información** | **¿Qué datos se utilizan?** Nombre del producto, precio de compra, precio de venta, fecha de caducidad y datos de los proveedores. |
| **Problemas** | **¿Qué dificultades existen?** Pérdida de tiempo en conteos manuales, lentitud al buscar precios, disponibilidad y falta de alertas de stock mínimo, duplicación de pedidos y productos faltantes. |
| **Necesidades** | **¿Qué debería mejorar?** Automatizar el registro de compras y ventas, actualización del stock y generación de reportes con la cantidad de los productos. |
| **Reglas** | **¿Qué condiciones deben cumplirse?** Actualización inmediata del inventario tras una venta, enviar una notificación cuando un producto esté a punto de acabarse, conocer todos los productos con sus cantidades en stock. |
| **Excepciones** | **¿Qué ocurre cuando algo sale mal?** Manejo de botellas rotas, devoluciones de clientes y errores en el manejo de precios con el inventario manual. |
| **Restricciones** | **¿Qué limitaciones existen?** Presupuesto para infraestructura, uso de equipos informáticos existentes en el local y poca experiencia previa del personal con nuevos sistemas. |

### 4.2 Temas fuera del alcance inicial
Indicar qué aspectos no serán investigados en esta primera interacción.

| Tema | Motivo |
| :--- | :--- |
| **Venta online / Comercio electrónico** | El sistema está diseñado con el fin de controlar el inventario de la licorería E35. |
| **Integración automática con sistema de proveedores externos** | Se requiere una coordinación técnica avanzada al igual que una infraestructura externa. |
| **Estados financieros** | El sistema abarca la gestión operativa del inventario, entradas/salidas y las alertas de stock, dejando el estado financiero para etapas futuras. |

---

## 5. Stakeholder

### 5.1 Identificación

| Nombre | Rol | Organización | Relación con el proceso | Nivel de conocimiento |
| :--- | :--- | :--- | :--- | :--- |
| Caterine Parreño | Administradora de la licorería | Licorería | Administración | Alto |
| María Parreño | Personal | Licorería | Atención al cliente | Alto |
| Alex Mora | Personal | Licorería | Stakeholder | Medio |

### 5.2 Información que se espera obtener del stakeholder
El equipo considera que el stakeholder puede proporcionar información relacionada con:
* Proceso actual.
* Problemas.
* Necesidades.
* Actores.
* Reglas de negocio.
* Excepciones.
* Restricciones.
* Prioridades.
* Expectativas.

---

## 6. Técnica de elicitación

### 6.1 Técnica seleccionada
**Técnica principal: Entrevista**

La entrevista es una técnica ideal para el proyecto ya que permite una interacción directa con los Stakeholders y esto facilita a:
* **Profundizar:** Conocer mediante preguntas tanto al personal como a la dueña de qué trata el negocio, qué rol tiene cada una y el problema principal del negocio.
* **Aclaración en tiempo real:** Se realizan preguntas de profundización y la solicitud de ejemplos prácticos con el fin de obtener más detalles sobre las necesidades del negocio.
* **Comprensión de expectativas:** Ayuda con las necesidades reales del negocio, reduciendo las ambigüedades en los requerimientos.

### 6.2 Técnicas complementarias
* [x] Observación.
* [ ] Cuestionario.
* [x] Análisis documental.
* [ ] Brainstorming.
* [ ] Workshop.
* [ ] Prototipado.
* [x] **Otra:** Entrevista semiestructurada.

**Justificación:**
* **Observación:** Se aplicó cuando la entrevistada mostró la hoja física que utiliza para registrar las ventas diarias. Además, se mostraron los sellos de seguridad de los productos, lo que permitió conocer cómo se realizan algunos procesos del negocio.
* **Análisis documental:** Se identificó parcialmente cuando se presentó la hoja de registro de ventas y se explicó el uso de facturas y registros manuales de inventario. Esto permitió conocer cómo se almacena actualmente la información. Sin embargo, no se evidencia una revisión detallada de estos documentos.
* **Entrevista semiestructurada:** Se utilizó porque la entrevistadora realizó preguntas previamente orientadas a conocer el funcionamiento del negocio, pero también formuló preguntas adicionales según las respuestas recibidas. Esto permitió profundizar en los problemas de inventario, ventas, caja y abastecimiento.

---

## 7. Plan de la entrevista

| Elemento | Planificación |
| :--- | :--- |
| **Fecha** | 11/10/2026 |
| **Hora** | 20:30 pm |
| **Duración** | 30 minutos |
| **Modalidad** | Virtual |
| **Entrevistado** | Caterine Parreño / María Parreño |
| **Entrevistadores** | Naomi Vallejo, Paula Camacho, Gabriel Guambo |
| **Responsable de dirigir** | Doménica Viscarra, Katherine Santamaría |
| **Responsable de registrar** | Misael Quishpe |
| **Responsable de controlar tiempo** | Naomi Vallejo |

---

## 8. Roles durante la entrevista
Definir qué integrante será responsable de cada actividad.

| Responsabilidad | Integrante |
| :--- | :--- |
| **Dirigir la entrevista** | Naomi Vallejo, Paula Camacho |
| **Realizar preguntas** | Naomi Vallejo, Paula Camacho, Gabriel Guambo |
| **Tomar notas** | Misael Quishpe |
| **Controlar el tiempo** | Naomi Vallejo |
| **Registrar información importante** | Naomi Vallejo, Katherine Santamaría |
| **Observar y detectar temas pendientes** | Doménica Viscarra, Katherine Santamaría |

> *Nota: los roles pueden combinarse cuando sea necesario.*

---

## 9. Estructura de la entrevista
La entrevista se organizará en las siguientes etapas:

### 9.1 Introducción
* **Saludo (Diálogo entrevista virtual):**
  * **Naomi (Entrevistadora):** Buenas noches, me presento, soy Naomi. ¿Podrían ayudarme con su nombre, por favor?
* **Presentación (Diálogo entrevista virtual):**
  * **Mari (Entrevistada 1):** Yo soy la señora Mari Parreño.
  * **Katherine (Entrevistada 2):** Mi nombre es Katherine Parreño.

### 9.2 Comprensión del contexto
**Investigar:**
* **¿A qué se dedica su negocio?**
  Es una licorería abierta desde 2024 y vende bebidas alcohólicas y no alcohólicas embotelladas, como licores, cerveza, whisky, ron, vinos, aguardientes, bebidas saborizadas, gaseosas, energizantes y agua, aunque también se vende snacks, dulces y cosas para picar manejando más de 200 productos y atiende todos los días, de domingo a domingo, de 2:00 p. m. a 1:00 a. m.
* **¿Cuál es el rol que desempeña en el negocio?**
  Mary es la encargada de vender y tiene contacto directo con los proveedores y los clientes. También recibe los pedidos y revisa cada producto con la factura. Katty es la administradora y propietaria, y es quien hace los pedidos a los proveedores.
* **¿Cuál es el problema principal del negocio?**
  El problema principal es el control del inventario ya que no pueden llevar un control diario de la mercadería que sale porque los productos rotan mucho y al final del día no tienen un reporte con las cantidades que hay causando que dupliquen pedidos de productos que ya tienen, lo que deriva en un descuadre de la caja al no poder anotar todas las ventas o pedidos, especialmente en fines de semana que es cuando más flujo de gente existe.
* **¿Quién realiza el inventario?**
  Dos personas: Mary y Katty. Mary lo hace de forma manual mientras atiende clientes por lo que a veces se queda a medias; además Katty hace una revisión rápida para armar el pedido semanal a los proveedores y Mary le avisa a Katty por mensaje o por teléfono lo que falta, que es normalmente una vez por semana.

### 9.3 Identificación de problemas
**Investigar:**
* **¿Cómo ustedes resuelven este problema o qué alternativa han utilizado para resolver estos problemas?**
  La alternativa que Katty ha ocupado muchas de las veces es hacer el pedido al proveedor que más rápido nos puede entregar. Nuestro proveedor nos entrega 2 días a la semana, es decir, el martes y el jueves el producto, pero si algo se nos pasó de vender o de hacer el pedido se recurre a ellos.
* **¿Cómo llevan el registro de sus productos?**
  En cada producto el registro es manual, Mary anota en un cuaderno toda la salida de productos, también colocan una pegatina con el sello de la empresa con el monto y la fecha, ya que se debe reservar los licores para cada venta.
* **¿Tiene algún registro de la entrada de productos?**
  Los dueños de la licorería siguen anotando los productos manualmente en hojas; cuando hay una mayor afluencia de clientes no tienen el tiempo de anotar y llevar un buen registro de entrada y salida de los productos.
* **¿Con qué frecuencia realizan el inventario?**
  El negocio hace inventario cada 4 o cada 7 días y tienen problemas porque cada que se hace el inventario llegan clientes haciendo que el inventario se quede a medias en hacer el registro de los productos entrantes.

### 9.4 Identificación de necesidades
**Investigar:**
* **¿Qué debería mejorar?**
  Lo que se debería mejorar es el control de inventario porque todo se registra a mano en hojas y necesitan una solución para ello, además de que con esa solución se logre un cuadre de caja diario que sea confiable y un lugar donde registrar los gastos para no depender de la memoria al final del día; también quieren dejar de hacer doble trabajo ya que anotan las ventas en una hoja y las entradas y salidas del inventario en otra.
* **¿Qué resultado se espera conseguir?**
  Se espera tener un inventario al día con el que puedan saber en cualquier momento qué producto falta y cuántas unidades quedan, y que la caja cuadre con las ventas y pedidos realizados en el día.
* **¿Qué actividades son especialmente problemáticas?**
  La actividad más problemática es anotar las ventas en las horas de mucha afluencia como las noches y los fines de semana porque con varios clientes a la vez se les pasan productos, transferencias o gastos; también es problemática la revisión manual del inventario ya que toma mucho tiempo y a menudo queda a medias porque hay que atender a los clientes y con más de 200 productos el hecho de registrar producto por producto las entradas y salidas es muy complejo, sobre todo con artículos pequeños que se venden muchas veces, como cigarrillos, chupetes y chicles.
* **¿Qué información sería importante conocer?**
  La cantidad de producto mínimo que suelen tener en stock antes de pedir a los proveedores, ya que varía demasiado entre cada producto, y también un ejemplo de cómo es el ingreso, salida y venta al ser registrada manualmente.

### 9.5 Excepciones y reglas
**Investigar:**
* **¿Qué ocurre cuando algo sale mal?**
  Cuando falta o sobra dinero en la caja debido al registro manual durante horas de alta afluencia. Al final del día no coinciden los valores porque se olvidó anotar una venta, no se registró un gasto menor realizado en el momento o se confundieron transferencias bancarias. El personal termina teniendo que intentar acordarse o "adivinar" en qué se gastó o qué no se anotó.
  Cuando un producto de alta rotación se agota imprevistamente y no hay tiempo para el pedido normal, recurren a un proveedor secundario que vende más costoso o intentan ofrecer un producto sustituto al cliente; si el cliente no lo acepta, se pierde la venta.
  Si un proveedor entrega botellas rotas, la encargada de ventas realiza la verificación al momento de la entrega con la factura y el proveedor realiza el cambio inmediatamente.
* **¿Qué situaciones especiales existen?**
  Cuando hay mayor afluencia de clientes, principalmente durante los fines de semana en horarios nocturnos. En estos momentos se complica anotar cada venta en papel. De igual manera, en temporadas de alta demanda cambia el patrón de consumo: no se dejan de pedir los productos habituales, pero aumenta significativamente la venta y demanda de whiskies y champán, requiriendo aumentar el stock general y el presupuesto de compra.
* **¿Qué reglas deben cumplirse?**
  Cumplir el horario de atención permitido para licorerías a nivel nacional, de lunes a domingo desde las 14:00 pm hasta la 01:00 am. Además, todo licor embotellado que se ponga a la venta debe contar obligatoriamente con su sello de seguridad visible, garantizando que el producto no sea adulterado.
* **¿Quién puede tomar determinadas decisiones?**
  La propietaria decide qué licores comprar, realiza los pedidos a los proveedores y define la cantidad de cada licor que se va a comprar; además, gestiona el inventario según las temporadas.

### 9.6 Cierre
* **Resumir lo entendido:**
  La licorería opera de domingo a domingo en un horario de 14:00 a 01:00 y maneja un catálogo de más de 200 productos, abarcando licores, cervezas, bebidas no alcohólicas, snacks y artículos menores como cigarrillos, caramelos, etc. Actualmente, el control de stock se lleva a cabo de forma manual mediante hojas de papel con la fecha del día.
  La problemática central radica en la dificultad para mantener un control de inventario en tiempo real y realizar un cuadre de caja exacto al final de cada jornada. Durante los momentos de mayor afluencia de clientes, el registro manual resulta poco viable, omitiéndose el apunte de algunas ventas y pequeños gastos en efectivo. Esto genera incongruencias de dinero sobrante o faltante. La consecuencia directa es la duplicación accidental de compras o el agotamiento imprevisto de productos de alta rotación como aguas, obligando a acudir a proveedores secundarios más costosos o a la pérdida de ventas por falta de stock mínimo.
* **Confirmar información importante:**
  A través de la entrevista se confirma la división clara de funciones entre las dos colaboradoras, donde Katherine ejerce el rol administrativo tomando decisiones de abastecimiento y gestión, mientras que María Alexandra se encarga de la atención al cliente, el cobro diario y la recepción de los pedidos.
  En cuanto al reabastecimiento, los licores y cervezas se solicitan mediante WhatsApp o aplicaciones móviles con entrega a domicilio, mientras que los snacks y aperitivos se compran presencialmente en mayoristas. También es obligatorio verificar los sellos de seguridad de los licores al momento del ingreso para garantizar su autenticidad.
  Respecto al comportamiento de las ventas, la cerveza es el producto con rotación constante durante todo el año, pero en festividades de fin de año se incrementa notablemente la demanda de licores de mayor valor como el whisky y el champán.
* **Preguntar si existe algún aspecto relevante que no haya sido tratado:**
  Información pendiente por recolectar.
* **Identificar temas que deberán investigarse posteriormente:**
  En una etapa posterior será necesario verificar la infraestructura tecnológica con la que cuenta el local, como computadoras, conexión a internet o lectores de barras. Además, quedará pendiente definir el proceso para registrar pérdidas o productos dañados, aparte de precisar los reportes de ventas que la administración requiere revisar periódicamente.

---

## 10. Banco de preguntas

### 10.1 Contexto

| ID | Pregunta | Objetivo |
| :--- | :--- | :--- |
| **P-01** | ¿Qué productos vende en su negocio? | Identificar información general de los productos |
| **P-02** | ¿Cómo lleva el registro de sus productos, muéstrenos un ejemplo? | Comprender el proceso de registro |
| **P-03** | ¿Quién realiza el inventario y con qué frecuencia? | Identificar actores y frecuencia de la actividad |
| **P-04** | ¿Qué productos son los más vendidos y cuál es la temporada de mayor venta? | Identificar información de ventas y demanda |
| **P-05** | ¿De qué productos se reabastecen ustedes mismos y cuáles los reabastece un proveedor? | Identificar actores y responsabilidades en el proceso |

### 10.2 Problemas

| ID | Pregunta | Objetivo |
| :--- | :--- | :--- |
| **P-06** | ¿Qué problemática existe actualmente en el negocio? | Identificar problemas actuales |

### 10.3 Necesidades

| ID | Pregunta | Objetivo |
| :--- | :--- | :--- |
| **P-07** | ¿Con qué cantidad de productos necesita reabastecer el stock? | Identificar necesidades de inventario |
| **P-08** | ¿A qué característica le da más importancia a los productos (nombre, grados alcohol, marca)? | Identificar criterios de preferencia |

### 10.4 Proceso y comportamiento

| ID | Pregunta | Objetivo |
| :--- | :--- | :--- |
| **P-09** | ¿Si un producto no se vende qué hacen con su restante? ¿Al salir un producto nuevo a la venta con qué cantidad se abastece? | Comprender flujo y excepciones del proceso |
| **P-10** | ¿En fechas de alta demanda qué cambios de abastecimiento presenta el negocio? | Comprender comportamiento ante variaciones de demanda |

### 10.5 Reglas y restricciones

| ID | Pregunta | Objetivo |
| :--- | :--- | :--- |
| **P-11** | ¿Cuál es el horario de los proveedores? | Identificar restricciones de tiempo |
| **P-12** | ¿Los proveedores tienen un horario establecido para las visitas? | Identificar reglas operativas |
| **P-13** | ¿Tiene algún control de calidad para el ingreso de los productos? | Identificar reglas y restricciones de calidad |

### 10.6 Preguntas de profundización
Estas preguntas deberán utilizarse cuando una respuesta necesite mayor detalle:
* ¿Qué alternativas ha utilizado para resolver ese problema?
* ¿Utiliza una plataforma como Excel o en dónde lleva el registro?
* ¿El personal le avisa al propietario la falta de productos?
* ¿Cuál es el producto que tiene mayor prioridad de compra y con qué frecuencia pide ese producto?
* ¿Qué hace en caso de que el proveedor no llegue el día establecido?
* ¿Esta cantidad aplica para todos los productos o solo para productos específicos?
* En caso de que el proveedor entregue mercadería en mal estado, ¿cómo resuelve este problema?
* ¿Aparte del control de calidad tiene otros reglamentos?

---

## 11. Buenas prácticas consideradas

| Buena práctica | ¿Cómo la aplicaremos? |
| :--- | :--- |
| **Utilizar preguntas abiertas** | Formular preguntas amplias como *"¿Qué problemática existe actualmente?"* para obtener explicaciones detalladas. |
| **No asumir información** | Preguntar directamente sobre el registro de productos sin dar por sentado el uso de herramientas específicas. |
| **Escuchar activamente** | Prestar atención sin interrumpir mientras se explican los procesos e inventarios. |
| **Solicitar ejemplos** | Pedir una demostración práctica al consultar *"¿Cómo lleva el registro..., muéstrenos un ejemplo?"*. |
| **Realizar preguntas de seguimiento** | Usar repreguntas de profundización para aclarar o ampliar respuestas incompletas. |
| **Investigar excepciones** | Averiguar situaciones atípicas como cambios en fechas de alta demanda o falta de proveedores. |
| **Evitar imponer soluciones** | Preguntar sobre necesidades de stock sin sugerir respuestas o sistemas predefinidos. |
| **Confirmar información** | Repetir y validar las respuestas para evitar malentendidos. |
| **Registrar información** | Tomar apuntes durante la entrevista. |
| **Mantener neutralidad** | Consultar sobre preferencias de productos sin proporcionar una opinión. |

---

## 12. Riesgos durante la elicitación
Identificar posibles dificultades.

| Riesgo | Consecuencia | Acción preventiva |
| :--- | :--- | :--- |
| **El stakeholder proporciona información incompleta** | Requerimientos ambiguos | Realizar preguntas de profundización |
| **El equipo asume una solución** | Requerimientos sesgados | Separar problema y solución |
| **Falta de tiempo** | Temas sin investigar | Priorizar preguntas |
| **Respuestas contradictorias** | Requerimientos inconsistentes | Registrar y solicitar aclaración |
| **Se pierde información** | Información no trazable | Asignar responsable de documentación |

---

## 13. Criterios para finalizar la entrevista
La entrevista no necesariamente termina cuando se acaban las preguntas. Antes de finalizar, el equipo deberá verificar:

* [x] Comprendemos el problema principal.
* [x] Identificamos los actores principales.
* [x] Comprendemos el proceso actual.
* [x] Identificamos las principales dificultades.
* [x] Identificamos necesidades.
* [x] Identificamos reglas de negocio relevantes.
* [x] Identificamos restricciones conocidas.
* [x] Investigamos situaciones excepcionales.
* [x] Registramos información que requiere aclaración.
* [x] Confirmamos con el stakeholder los puntos principales.

---

## 14. Preparación para el análisis posterior
Después de la entrevista, la información será organizada en una nueva versión del documento. El equipo deberá transformar progresivamente:

```text
Información obtenida
         ↓
Problemas identificados
         ↓
Necesidades
         ↓
Requerimientos
         ↓
Validación
         ↓
Priorización