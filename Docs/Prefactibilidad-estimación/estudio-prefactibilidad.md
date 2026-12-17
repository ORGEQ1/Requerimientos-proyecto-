# Estudio de Prefactibilidad v0.1

**Pontificia Universidad Católica del Ecuador, Sede Ambato**
Escuela de Hábitat, Infraestructura y Creatividad · Carrera de Sistemas de Información

| Campo | Valor |
|---|---|
| Proyecto | Inventario E35 |
| Cliente | Licorería E35 (Riobamba, Ecuador) |
| Asignatura | Ingeniería de Requerimientos |
| Nivel y paralelo | Tercero "A" |
| Resultado de aprendizaje | RdA3 – Criterio 1 |
| Equipo | Equipo N.º 1 |
| Integrantes | Gabriel Guambo, Naomi Vallejo, Katherine Santamaría, Paula Camacho, Misael Quishpe, Doménica Viscarra |
| Versión | 0.1 |
| Fecha | 16/12/2026 |
| Docente | Ing. Alex Mora. Mg. |
| Periodo académico | 2PO2026 |

> **Cómo usar esta plantilla.** Los bloques que empiezan con **Qué recopilar** indican la información que deben reunir; bórrenlos al terminar. Todo lo que está entre corchetes `[...]` debe reemplazarse por contenido del equipo.

---

## Control de versiones

> **Qué recopilar.** Registren cada versión que se suba al repositorio. Usen el mismo número de versión del commit o de la etiqueta en GitHub y el código de la tarea de Jira.

| Versión | Fecha | Autor | Descripción del cambio | Tarea Jira |
|---|---|---|---|---|
| 0.1 | [16/12/2026] | [Naomi Vallejo] | Primera versión del estudio | [IR1-48 Prefactibilidad] |
| | | | | |
| 0.1 | [16/12/2026] | [Doménica Viscarra] | Primera versión del estudio | [IR1-47 Prefactibilidad] |
| | | | | |
| 0.1 | [16/12/2026] | [Paula Camacho] | Levantamiento de información, diagnóstico y requisitos clave. | [IR1-27 prefactibilidad] |
| | | | | |
| 0.1 | [16/12/2026] | [Misael Quishpe] | Primera versión del estudio | [IR1-46 Prefactibilidad] |
| | | | | |
| 0.1 | [16/12/2026] | [Katherine Santamaría] | Declaración de IA | [IR1-49] |

---

## 1. Resumen ejecutivo

La Licorería E35 de Riobamba registra en papel las compras, las ventas y los gastos de caja. Según la primera entrevista, el personal cuenta la mercadería cada cuatro o siete días. Como la misma persona atiende el mostrador, el conteo suele quedar a medias. Cuando la administradora prepara un pedido con información incompleta, puede comprar de nuevo un producto que aún tiene o dejar fuera otro que está por agotarse.

La dificultad aumenta por la noche y durante los fines de semana. El personal anota la venta en una hoja y la salida del producto en otra. Si anota el cobro y olvida descontar la salida, la hoja de inventario indica que aún queda mercadería que ya se vendió. También hay diferencias al cerrar la caja si se olvida anotar un gasto menor o si se cuenta como efectivo un pago hecho por transferencia.

El estudio compara tres alternativas para integrar inventario, ventas y caja. La aplicación web a medida, Inventario E35, cubriría los siete requisitos eliminatorios, pero su desarrollo tomaría 33 semanas. Google Sheets y Forms requerirían cuatro semanas y cumplirían solo parcialmente cinco de esos requisitos. Por ese motivo, esta opción queda descartada.

Loyverse obtiene la mayor puntuación inicial (3,70 sobre 5), seguido de Inventario E35 (3,45). De las seis semanas previstas para su implantación, una se dedicaría a la configuración inicial, dos a la adaptación, dos a las pruebas y una a la migración y capacitación. Su viabilidad depende de comprobar si permite impedir el borrado de productos y conservar el historial y exigir factura en las compras posteriores al inventario inicial.

Con los supuestos del equipo, Loyverse requeriría una inversión inicial de USD 700 y un costo anual de USD 847,50. El beneficio bruto estimado de USD 3.315 al año permitiría recuperar la inversión en 3,4 meses. A cinco años y con una tasa de descuento del 10 %, el valor actual neto (VAN) sería de USD 8.654. Si el equipo asumiera el trabajo y los costos directos del desarrollo a medida, Inventario E35 pasaría al primer lugar con 4,05 puntos.

---

## 2. Introducción

### 2.1 Propósito del estudio

Se documenta cómo se controla la mercadería y cómo se cuadra la caja en la Licorería E35. Con los requisitos recogidos en las entrevistas, compara tres alternativas para registrar las operaciones sin demorar la atención en el mostrador.

### 2.2 Alcance del estudio

El levantamiento abarca el inventario por unidades, las compras con factura, la reposición, las ventas presenciales, la caja y los gastos. Incluye contactos, permisos, reportes, bajas, ajustes, devoluciones y anulaciones. Según la cuarta entrevista, el contador recibirá el reporte de compras sin acceso propio. Siguen abiertos los permisos adicionales del vendedor y las reglas de crédito, reintegro y anulación.

Quedan fuera la facturación ante el SRI, las declaraciones, los estados financieros, el comercio electrónico y las conexiones automáticas con proveedores, bancos y WhatsApp. En esta etapa de prefactibilidad, los costos, plazos y beneficios son estimaciones sujetas a confirmación.

### 2.3 Documentos de referencia

Las rutas corresponden al repositorio [ORGEQ1/Requerimientos-proyecto-](https://github.com/ORGEQ1/Requerimientos-proyecto-).

| Documento | Versión | Ubicación en el repositorio |
|---|---|---|
| Project Charter | v0.01 | [Docs/Project_Charter](https://github.com/ORGEQ1/Requerimientos-proyecto-/tree/main/Docs/Project_Charter) (30/09/2026). |
| Documento de Elicitación | v0.3 | [Docs/02-elicitacion](https://github.com/ORGEQ1/Requerimientos-proyecto-/tree/main/Docs/02-elicitacion) (16/11/2026). |
| Documento de Requisitos | v0.3 | [Docs/03-requisitos](https://github.com/ORGEQ1/Requerimientos-proyecto-/tree/main/Docs/03-requisitos) (16/11/2026). |
| Modelo de casos de uso | v0.3 | [Docs/04-casos de uso](https://github.com/ORGEQ1/Requerimientos-proyecto-/tree/main/Docs/04-casos%20de%20uso) (15/12/2026). |
| Diagramas de procesos | v0.3 | [Docs/04-casos de uso](https://github.com/ORGEQ1/Requerimientos-proyecto-/tree/main/Docs/04-casos%20de%20uso) (15/12/2026). |

Para reconstruir el proceso manual se consultaron Elicitación v0.1 y Requisitos v0.1. Elicitación v0.2 detalla los equipos y Casos de uso v0.2 aporta una estimación del volumen de ventas.

### 2.4 Normas y estándares aplicados

| Norma | Uso en este estudio |
|---|---|
| [ISO/IEC/IEEE 29148:2018](https://www.iso.org/standard/72089.html) | Comprobar la factibilidad de cada requisito según los recursos y el plazo previstos. |
| [ISO/IEC/IEEE 15288:2023](https://www.iso.org/standard/81702.html) | Analizar el negocio y comparar las alternativas con criterios comunes. |
| [LOPDP (2021) y Reglamento (2023)](https://www.spdp.gob.ec/docs/proteccion-de-datos-personales/general/normativa/) | Revisar la finalidad, la base legal, el acceso y la conservación de los datos de contacto. |
| [Ley Orgánica de Salud, art. 47](https://www.conasa.gob.ec/biblioteca-conasa/Otros/Ley%20Org%C3 %A1nica%20de%20Salud.pdf) | Verificar en el mostrador que no se entregue alcohol a menores de 18 años. |
| [Reglamento de Comprobantes de Venta, Retención y Documentos Complementarios](https://www.sri.gob.ec/o/sri-portlet-biblioteca-alfresco-internet/descargar/9fb49475-f058-49a1-b08a-f31bf4deb074/Reglamento_Comprobantes_Venta_RetencionYDC_29122023.pdf) | Distinguir la venta interna de la emisión de facturas y notas de crédito ante el SRI. |

---

## 3. Diagnóstico de la situación actual

### 3.1 Descripción del sistema actual

**Recepción y reposición.** Caterine Parreño decide qué comprar y en qué cantidad. María Parreño recibe los pedidos, compara los productos con la factura y revisa los sellos y el estado de las botellas. Si una llega rota, solicita el cambio al proveedor en la entrega. Las entradas se anotan a mano. María comunica los faltantes por teléfono o mensaje y Caterine revisa las existencias antes de pedir. Cuando un artículo se agota antes de la entrega habitual, recurren a un proveedor más caro u ofrecen un sustituto.

**Venta y cobro.** Quien atiende el mostrador también cuenta la mercadería. Cada vez que llega un cliente interrumpe el conteo para despachar, cobrar y anotar la venta. Los fines de semana es fácil pasar por alto artículos pequeños como chicles o cigarrillos. Si el cliente combina efectivo y transferencia, hay que distinguir cuánto ingresó por cada medio y cuánto corresponde devolver. La administradora señaló que la mayor dificultad es seleccionar los productos con rapidez mientras esperan otros clientes.

**Gastos y cierre.** Al terminar la jornada, la administradora cuenta el dinero y contrasta el resultado con las ventas y los retiros anotados. Cuando falta un apunte, el personal intenta recordar si hubo un gasto menor o si parte de una venta se pagó por transferencia. Una venta de madrugada puede pertenecer a la misma caja que las de la tarde anterior. El corte lo determina la administradora. La facturación electrónica se realiza por separado en el portal del SRI.

**Herramientas y registros.** El personal usa cuadernos y hojas sueltas para anotar los movimientos. Según la segunda entrevista, el teléfono es el dispositivo de uso habitual y el portátil sirve de apoyo. El personal depende de una conexión estable a internet para verificar las transferencias.

### 3.2 Datos del negocio

En las tablas, E1 corresponde a la entrevista con Caterine y María Parreño del 11/10/2026. E2 y E3 identifican las sesiones con Caterine Parreño del 03/11/2026 y del 16/11/2026. E4 corresponde a la cuarta entrevista, recogida en el modelo de casos de uso del 15/12/2026.

| Indicador | Valor | Unidad | Fuente |
|---|---|---|---|
| Horario de atención | 14:00 a 01:30 | hora local | Requisitos v0.3. |
| Disponibilidad solicitada | 24 | horas al día | Requisitos v0.3. |
| Intervalo entre conteos | 4 o 7 | días | E1, Elicitación v0.1. |
| Listado recibido | 128 | productos | E3, Elicitación v0.3. |
| Días de atención | 7 | días por semana | E1, Elicitación v0.1. |
| Administración | 1 | cuenta prevista | E2 y E4, modelo v0.3. |
| Ventas | 3 | cuentas previstas | E2 y E4, modelo v0.3. |

**Catálogo y reposición.** En la primera entrevista se mencionaron más de 200 productos. El listado entregado para la tercera entrevista contiene 128 y en esa sesión se trabajó con 125. Para establecer cuántos productos se venden actualmente hay que comparar el listado con el inventario físico y establecer el mínimo de cada artículo.

**Volumen de ventas.** El caso de uso CU-08 de la versión 0.2 estimaba entre 50 y 150 ventas diarias. La versión 0.3 no confirma esa frecuencia. Ese intervalo no permite establecer el promedio de ventas del local ni calcular el valor de las operaciones que se omiten en las horas de mayor afluencia.

**Datos por confirmar.** Se estima que cada mes se dedican 60 horas al conteo y al doble registro, se pierden 40 ventas, se realizan 8 compras urgentes y se acumulan USD 80 en faltantes de caja. El apartado 6.4.1 detalla estos supuestos.

### 3.3 Análisis PIECES

Las referencias E1 y E3 remiten a los apartados de Elicitación v0.1 y v0.3. Los códigos de la última columna corresponden al Documento de Requisitos v0.3.

| Categoría | Problema observado | Evidencia | Requisitos |
|---|---|---|---|
| Rendimiento | El registro se retrasa cuando se acumulan clientes. | E3, apartado 9.3. La prioridad es elegir el producto sin demorar el cobro. | RF-22<br>RNF-05 |
| Información | La cantidad anotada difiere de la disponible. | E1, apartado 9.4. Se omiten salidas de artículos pequeños. | RF-01<br>RF-12 |
| Economía | Una compra urgente eleva el costo de reposición. | E1, apartado 9.5. El proveedor alternativo cobra más. | RF-06<br>RF-32 |
| Control y seguridad | Es difícil explicar los descuadres de efectivo. | E1, apartado 9.5. Se confunden transferencias y se omiten retiros. | RF-14<br>RF-15<br>RF-27 |
| Eficiencia | El personal registra dos veces la misma salida. | E1, apartado 9.4. Ventas e inventario se anotan en hojas distintas. | RF-12 |
| Servicio | La falta de existencias puede costar una venta. | E1, apartado 9.5. El comprador puede rechazar el sustituto. | RF-06<br>RF-20 |

---

## 4. Requisitos clave para la evaluación

La selección sigue la numeración del Documento de Requisitos v0.3. La fuente identifica la entrevista con Caterine Parreño. Los apartados 5.2 y 7.2 comparan las alternativas frente a los siete requisitos eliminatorios.

| ID | Requisito | Tipo | Prioridad | Fuente |
|---|---|---|---|---|
| RF-04 | Impedir el borrado de productos y conservar su historial. | Funcional | Eliminatorio | E2 y E3 |
| RF-06 | Fijar un mínimo por producto y alertar al alcanzarlo. | Funcional | Obligatorio | E2 |
| RF-12 | Descontar las unidades una sola vez al registrar la venta interna. | Funcional | Eliminatorio | E2 y E3 |
| RF-15 | Descontar los gastos operativos de caja sin sumarlos al inventario. | Funcional | Obligatorio | E2 y E3 |
| RF-16 | Generar el reporte al cerrar la caja cuando lo decida la administradora, incluso pasada la medianoche. | Funcional | Eliminatorio | E3 |
| RF-24 | Permitir solo al administrador cambiar precios o dar descuentos. | Funcional | Eliminatorio | E3 |
| RF-25 | Combinar efectivo, transferencia y tarjeta de crédito hasta cubrir el total. | Funcional | Eliminatorio | E3 |
| RF-26 | Calcular el vuelto según el efectivo recibido y el aplicado al cobro. | Funcional | Obligatorio | E3 |
| RF-27 | Calcular diferencias al contar billetes y monedas por denominación. | Funcional | Obligatorio | E3 |
| RF-28 | Abrir caja automáticamente con la siguiente venta y fondo fijo o cero. | Funcional | Obligatorio | E3 |
| RF-32 | Registrar proveedor, productos, cantidades y precios con el último costo como referencia. | Funcional | Obligatorio | E3 |
| RNF-01 | Ofrecer acceso web las 24 horas. | No funcional | Obligatorio | E2 y E3 |
| RNF-02 | Usar el teléfono como equipo principal y el portátil como apoyo. | No funcional | Eliminatorio | E2 |
| RN-02 | Exigir factura de compra, salvo para el conteo manual inicial. | Regla de negocio | Eliminatorio | E2 |
| RN-07 | Usar como costo el último precio de compra, separado del de venta. | Regla de negocio | Obligatorio | E3 |

**Relación con los procesos.** El registro de la venta (CU-08, PR-02) vincula la salida de inventario con el cobro. El cierre (CU-10, PR-05) distingue el efectivo de las transferencias y tarjetas. La compra (CU-05, PR-03) identifica las unidades recibidas y el último costo.

---

## 5. Soluciones candidatas

Los códigos RF, RNF y RN corresponden al Documento de Requisitos v0.3 (sección 4). El documento de casos de uso v0.3 numera varios RF de otra manera, por lo que aquí se usan sus identificadores CU y PR, y los RF de la sección 4. Las cifras marcadas con **(S)** son supuestos del equipo que deben confirmarse.

### 5.1 Descripción de las alternativas

**Alternativa A: aplicación web a medida “Inventario E35”.** Aplicación web adaptable al teléfono y al portátil, con base de datos central, que cubre los 15 casos de uso (CU-01 a CU-15): acceso y permisos, productos, stock, compras, bajas, contactos, ventas, gastos, cierre de caja, reportes, inventario inicial, devoluciones y anulaciones. Se propone Python con Django y PostgreSQL en un servidor en la nube **(S)**. Habrá una cuenta administradora y tres de vendedor. El contador recibirá el reporte de compras sin acceso propio.

**Alternativa B: punto de venta comercial (SaaS) Loyverse.** Aplicación de punto de venta para teléfono con administración web. El plan base es gratuito e incluye ventas, inventario básico y alertas de stock bajo. Se contratarían tres complementos: gestión de empleados (USD 25 al mes), inventario avanzado (USD 25 al mes) e historial de ventas ilimitado (USD 7 al mes), con pago anual de USD 250, 250 y 70 por local, sin impuestos (Loyverse, consulta del 16/12/2026: <https://loyverse.com/pricing>). Permite dividir pagos, restringir descuentos por permisos y manejar turnos de caja. Se adapta por configuración, no por programación.

**Alternativa C: mejora del proceso actual con Google Sheets y Google Forms.** Los cuadernos y hojas sueltas se reemplazan por formularios llenados desde el teléfono y hojas de cálculo con fórmulas para stock, alertas, compras, ventas y caja. Aprovecha los dispositivos existentes, pero los permisos, la integridad de los datos y el descuento de stock dependen de la configuración de las hojas y de la disciplina del personal.

### 5.2 Matriz de sistemas candidatos

| Característica | A: a medida | B: Loyverse | C: Google Sheets y Forms |
|---|---|---|---|
| Qué se automatiza | Inventario, compras, ventas, gastos, caja, contactos, devoluciones y reportes (CU-01 a CU-15) | Ventas, inventario, compras, empleados y turnos de caja | Registro y cálculos básicos de inventario, ventas y caja |
| Tecnología o producto | Django y PostgreSQL **(S)** | Loyverse POS y tres complementos | Google Workspace |
| Dónde quedan los datos | Servidor en la nube en EE. UU. **(S)** | Nube del proveedor; país por verificar | Nube de Google; país por verificar |
| RF-04: impedir el borrado de productos y conservar el historial | Sí | Parcial: restringe al vendedor; el propietario puede eliminar artículos | Parcial: protección de rangos |
| RF-12: descontar las unidades una sola vez | Sí | Sí | Parcial: depende de fórmulas y de evitar envíos duplicados |
| RF-16: cerrar caja cuando decida la administradora | Sí | Sí, mediante turnos | Parcial: cierre manual |
| RF-24: solo el administrador cambia precios o da descuentos | Sí | Sí, con gestión de empleados | Parcial |
| RF-25: pago combinado | Sí | Sí | Parcial: registro manual de cada importe |
| RNF-02: teléfono como equipo principal | Sí | Sí | Sí, con limitaciones para consultar hojas |
| RN-02: exigir factura de compra, salvo en el conteo inicial | Sí | Parcial: se controla por procedimiento | Sí, como campo obligatorio del formulario |
| Inversión inicial (USD) | 31.222 | 700 | 860 |
| Costo anual (USD) | 1.030 | 847,50 | 720 |
| Tiempo de implantación | 33 semanas | 6 semanas | 4 semanas |
| Soporte y mantenimiento | Equipo desarrollador, 8 h al mes **(S)** | Proveedor y 2 h al mes de apoyo local **(S)** | Apoyo local, 4 h al mes **(S)** |

Las funciones de Loyverse marcadas como disponibles o parciales deben comprobarse en la prueba gratuita de 14 días antes de decidir.

---

## 6. Pruebas de factibilidad

Escala: **5** excelente, sin riesgos; **4** buena, riesgos menores; **3** aceptable con condiciones; **2** débil; **1** no aceptable.

### 6.1 Factibilidad operativa

#### 6.1.1 Problemas PIECES que resuelve cada alternativa

| Categoría (problema, requisitos) | A | B | C |
|---|---|---|---|
| Rendimiento: registro lento con varios clientes (RF-22, RNF-05) | Resuelve: búsqueda y venta diseñadas para el local | Resuelve: pantalla de venta ya probada | Parcial: el formulario es lento con varios productos |
| Información: cantidad anotada distinta de la disponible (RF-01, RF-12) | Resuelve | Resuelve | Parcial |
| Economía: compras urgentes más caras (RF-06, RF-32) | Resuelve: mínimos y último costo | Resuelve en gran parte: alertas y órdenes de compra | Parcial: alerta solo al revisar la hoja |
| Control y seguridad: descuadres de caja (RF-14, RF-15, RF-27) | Resuelve, con conteo por denominaciones | Parcial: turnos y pagos, sin conteo por denominaciones | Parcial: fórmulas editables |
| Eficiencia: la salida se registra dos veces (RF-12) | Resuelve | Resuelve | Parcial |
| Servicio: venta perdida por falta de existencias (RF-06, RF-20) | Resuelve | Resuelve | Parcial |

Ninguna alternativa elimina por sí sola los errores de quien olvida registrar una venta ni reemplaza el conteo físico.

#### 6.1.2 Aceptación, resistencia al cambio y capacitación

La administradora participó en las entrevistas y planteó la necesidad. Todavía no se ha recogido la opinión de todos los vendedores sobre cada alternativa; debe hacerse antes de aprobar la solución.

- **Posible resistencia:** los vendedores pueden percibir que registrar en el teléfono los demora en horas de alta afluencia, o que el sistema los vigila, porque en la práctica actual el faltante de caja se descuenta al vendedor en turno.
- **Cómo reducirla:** prueba en un fin de semana con los vendedores, venta en pocos toques (RNF-05) y explicación de que cada operación queda con responsable.
- **Capacitación (S):** A, 6 horas por persona; B, 6 horas por persona; C, 6 horas por persona y revisión semanal de las hojas durante el primer mes.

#### 6.1.3 Resultado

| Alternativa | Puntaje (1–5) | Justificación |
|---|---|---|
| A | 4 | Cubre los seis problemas PIECES y los 15 casos de uso. Queda el riesgo de adopción por parte de los vendedores. |
| B | 3 | Mejora rápidamente ventas e inventario, pero no ofrece conteo por denominaciones (RF-27) ni apertura automática de caja (RF-28), y exige procedimientos para RF-04 y RN-02. |
| C | 2 | Es familiar y sencilla, pero mantiene pasos manuales y errores en RF-12, RF-16 y RF-25. |

### 6.2 Factibilidad técnica

#### 6.2.1 Infraestructura actual del cliente

| Recurso | Descripción | Cantidad |
|---|---|---|
| Teléfonos | Equipo de uso principal (E2); Android **(S)** | 2: uno de la administradora y uno del local **(S)** |
| Portátil | Equipo de apoyo (E2); Windows, 8 GB de RAM **(S)** | 1 **(S)** |
| Conectividad | Internet fijo y estable (E2); fibra de 50 Mbps **(S)** | 1 |
| Servidores o hosting | No se han identificado **(S)** | 0 |
| Sistemas existentes | Cuadernos y hojas sueltas; WhatsApp y aplicaciones para pedidos; portal del SRI; aplicaciones bancarias **(S)** | Varios |
| Lector de barras e impresora | Sin confirmar; no forman parte del alcance obligatorio | Por confirmar |

#### 6.2.2 Perfil técnico del equipo de desarrollo

Son seis integrantes a medio tiempo: SCRUM Master (Gabriel Guambo), Tester y Product Owner (Naomi Vallejo), Backend (Katherine Santamaría), Frontend (Paula Camacho), Full Stack (Misael Quishpe) y UX/UI (Doménica Viscarra).

- **Conocimientos disponibles (S):** programación orientada a objetos en Python, HTML, CSS, JavaScript básico, bases de datos SQL y control de versiones con GitHub.
- **Por aprender (S):** Django, despliegue en servidor, seguridad de aplicaciones web, respaldos y pruebas automatizadas.
- **Experiencia previa (S):** proyectos académicos; ningún sistema de ventas en producción.

#### 6.2.3 Evaluación por dimensión técnica

| Dimensión | A | B | C |
|---|---|---|---|
| Madurez tecnológica | Componentes maduros, producto por construir. **Medio** | Producto comercial en uso. **Bajo** | Herramientas maduras, solución armada a mano. **Medio** |
| Experiencia del equipo | Debe aprender framework y despliegue. **Alto** | Configuración y capacitación. **Bajo** | Hojas de cálculo conocidas. **Bajo** |
| Infraestructura necesaria | Equipos actuales y un servidor en la nube. **Medio** | Equipos actuales y suscripción. **Bajo** | Equipos actuales y cuentas de Google. **Bajo** |
| Integración con otros sistemas | No requiere integraciones; la facturación del SRI queda fuera. **Bajo** | No se requiere para el alcance. **Bajo** | Formularios y hojas enlazados. **Medio** |
| Seguridad (roles, cifrado, respaldos) | Se diseña a medida; requiere pruebas. **Medio** | Roles incluidos; respaldos a cargo del proveedor. **Bajo** | Permisos limitados y archivos compartibles. **Alto** |
| Escalabilidad y rendimiento | Suficiente para 4 usuarios y el catálogo actual. **Bajo** | Suficiente. **Bajo** | Se degrada al crecer el historial. **Medio** |
| Soporte y mantenimiento | Depende del equipo después de la entrega. **Alto** | Proveedor; sin control sobre cambios de precio o funciones. **Medio** | Depende de quien mantenga las fórmulas. **Alto** |

#### 6.2.4 Riesgos técnicos y prueba de concepto

| Riesgo | Alternativa | Mitigación |
|---|---|---|
| Errores que descuenten dos veces el stock o descuadren la caja | A | Transacciones en la base de datos, bloqueo de envíos repetidos y pruebas con ventas simultáneas |
| Poca experiencia del equipo en despliegue y seguridad | A | Prototipo temprano, revisión de código y restauración de un respaldo antes de usar datos reales |
| Requisitos eliminatorios que el producto no cumpla por completo | B | Comprobar RF-04 y RN-02 en la prueba gratuita |
| Edición o borrado accidental de fórmulas | C | Rangos protegidos y copia diaria |
| Corte de internet | A, B y C | Internet móvil de respaldo **(S)** y registro temporal en papel; A y C no operan sin conexión (RNF-03) |

**Prueba de concepto propuesta, aún no ejecutada:**

1. En A, desplegar una versión mínima con inicio de sesión y registrar desde dos teléfonos ventas con pago combinado sobre el mismo producto. Se aprueba si el stock se descuenta una sola vez y los pagos cuadran.
2. En B, cargar 20 productos en Loyverse, registrar ventas de madrugada, cerrar un turno e intentar borrar un producto y registrar una compra sin factura.

#### 6.2.5 Resultado

| Alternativa | Puntaje (1–5) | Justificación |
|---|---|---|
| A | 4 | Puede cumplir los siete requisitos eliminatorios. Los riesgos son la curva de aprendizaje y el mantenimiento. |
| B | 3 | Es la más madura, pero cumple solo parcialmente RF-04 y RN-02; es aceptable con condiciones. |
| C | 2 | Cumple parcialmente RF-04, RF-12, RF-16, RF-24 y RF-25. |

### 6.3 Factibilidad de cronograma

Fecha límite: **30/09/2027 (S)** · Tipo: **deseable** · Motivo: tener el sistema estable antes de la temporada de fin de año, cuando aumenta la demanda de whisky y champán.

Se supone un inicio el **04/01/2027 (S)**, con 38 semanas disponibles.

| Fase (semanas) | A | B | C |
|---|---:|---:|---:|
| Análisis y diseño o configuración | 6 | 1 | 1 |
| Construcción o adaptación | 20 | 2 | 1 |
| Pruebas | 4 | 2 | 1 |
| Migración y capacitación | 3 | 1 | 1 |
| **Total** | **33** | **6** | **4** |
| **Holgura frente a la fecha límite** | **5 semanas** | **32 semanas** | **34 semanas** |

| Alternativa | Puntaje (1–5) | Justificación |
|---|---|---|
| A | 3 | Las 33 semanas caben en el plazo si los seis integrantes mantienen 20 horas semanales. En el escenario pesimista tarda 36 semanas y la holgura baja a 2. |
| B | 5 | Se implanta en 6 semanas. |
| C | 5 | Se implanta en 4 semanas, aunque la rapidez no corrige sus limitaciones funcionales. |

Para reducir el riesgo, A se entregaría por fases: primero acceso, productos, compras, ventas y caja; después reportes, contactos y devoluciones.

### 6.4 Factibilidad económica

#### 6.4.1 Supuestos

1. Tarifa de desarrollo y soporte: USD 8 por hora **(S)**.
2. Horizonte de 5 años y tasa de descuento del 10 % anual.
3. Alojamiento de A: USD 262 al año **(S)**, calculado como servidor de 2 GB (USD 12 al mes), respaldo diario (30 % del servidor), almacenamiento de copias (USD 5 al mes) y dominio (USD 15 al año). Precios por verificar al contratar.
4. Loyverse: USD 570 al año por los tres complementos (consulta del 16/12/2026), más IVA del 15 % **(S)**: USD 655,50.
5. Google Workspace: USD 7 por usuario al mes para cuatro usuarios **(S)**: USD 336 al año.
6. Valor de la hora del personal del local: USD 2,75 **(S)**.
7. Ventas perdidas por falta de stock: 40 al mes, con margen de USD 2,50 por venta **(S)**: USD 1.200 al año.
8. Compras urgentes: 8 al mes, con sobrecosto de USD 15 cada una **(S)**: USD 1.440 al año.
9. Conteo y doble registro: 60 horas al mes **(S)**.
10. Faltantes de caja no recuperados: USD 80 al mes **(S)**: USD 960 al año.

#### 6.4.2 Estimación del esfuerzo y del costo de desarrollo

**a) Ronda Delphi del equipo** (horas; valores por confirmar por cada integrante **(S)**).

| Integrante | Ronda 1 (h) | Ronda 2 (h) |
|---|---:|---:|
| Gabriel Guambo | 2.800 | 2.700 |
| Naomi Vallejo | 2.300 | 2.600 |
| Katherine Santamaría | 3.200 | 3.000 |
| Paula Camacho | 2.600 | 2.700 |
| Misael Quishpe | 3.100 | 2.900 |
| Doménica Viscarra | 2.400 | 2.600 |
| **Mediana** | **2.700** | **2.700** |

Las diferencias se explicaron por los permisos pendientes del vendedor, las reglas de anulación y devolución y la experiencia en despliegue. En la segunda ronda se acordó dejar fuera la integración con el SRI y con bancos.

**b) EDT con PERT.** E = (O + 4M + P) ÷ 6; σ = (P − O) ÷ 6. Los paquetes mayores de 80 horas deben dividirse en tareas de 8 a 80 horas al planificar en Jira.

| Tarea | O | M | P | E | σ |
|---|---:|---:|---:|---:|---:|
| Análisis y diseño detallado | 100 | 140 | 200 | 143,3 | 16,7 |
| Arquitectura y base de datos | 90 | 130 | 190 | 133,3 | 16,7 |
| Acceso, usuarios y permisos (CU-01, CU-02) | 90 | 130 | 190 | 133,3 | 16,7 |
| Productos y consulta de stock (CU-03, CU-04) | 170 | 240 | 340 | 245,0 | 28,3 |
| Compras y devolución a proveedor (CU-05, CU-13) | 150 | 210 | 300 | 215,0 | 25,0 |
| Bajas, inventario inicial y ajustes (CU-06, CU-12) | 110 | 160 | 230 | 163,3 | 20,0 |
| Contactos (CU-07) | 60 | 90 | 140 | 93,3 | 13,3 |
| Ventas, anulación y devoluciones (CU-08, CU-14, CU-15) | 260 | 360 | 500 | 366,7 | 40,0 |
| Gastos y cierre de caja (CU-09, CU-10) | 150 | 220 | 320 | 225,0 | 28,3 |
| Reportes y pantalla de inicio (CU-11) | 130 | 180 | 260 | 185,0 | 21,7 |
| Seguridad, protección de datos y respaldos | 80 | 120 | 180 | 123,3 | 16,7 |
| Pruebas y corrección | 180 | 260 | 380 | 266,7 | 33,3 |
| Migración y despliegue | 40 | 70 | 110 | 71,7 | 11,7 |
| Capacitación | 30 | 40 | 60 | 41,7 | 5,0 |
| Gestión del proyecto | 130 | 180 | 250 | 183,3 | 20,0 |
| **Total** | | | | **2.590,0** | **87,5** |

Rango con 95 % de confianza (E ± 2σ): **2.415 a 2.765 horas**.

**c) Puntos de Caso de Uso.** Se cuentan los pasos del flujo principal de cada caso de uso v0.3. Simple (≤ 3) = 5; medio (4 a 7) = 10; complejo (> 7) = 15.

| ID | Caso de uso | N.º de transacciones | Clase | Peso |
|---|---|:---:|:---:|:---:|
| CU-01 | Iniciar sesión | 3 | Simple | 5 |
| CU-02 | Gestionar usuarios y permisos | 4 | Medio | 10 |
| CU-03 | Gestionar productos | 4 | Medio | 10 |
| CU-04 | Consultar stock | 4 | Medio | 10 |
| CU-05 | Registrar compra | 5 | Medio | 10 |
| CU-06 | Registrar baja de inventario | 4 | Medio | 10 |
| CU-07 | Gestionar contactos | 4 | Medio | 10 |
| CU-08 | Registrar venta | 6 | Medio | 10 |
| CU-09 | Registrar gasto de caja | 4 | Medio | 10 |
| CU-10 | Realizar cierre de caja | 5 | Medio | 10 |
| CU-11 | Generar reportes | 4 | Medio | 10 |
| CU-12 | Registrar inventario inicial y ajustes | 4 | Medio | 10 |
| CU-13 | Registrar devolución a proveedor | 4 | Medio | 10 |
| CU-14 | Anular venta registrada | 4 | Medio | 10 |
| CU-15 | Registrar devolución de cliente | 4 | Medio | 10 |
| **UUCW** | | | | **145** |

| Actor | Tipo | Peso |
|---|---|:---:|
| Administrador | Interfaz gráfica | 3 |
| Vendedor | Interfaz gráfica | 3 |
| **UAW** | | **6** |

Cliente, proveedor, contador y SRI no interactúan directamente con el sistema y no se cuentan como actores.

| Factor técnico | Peso | Calificación | Resultado | Justificación |
|---|:---:|:---:|:---:|---|
| T1 Sistema distribuido | 2 | 3 | 6 | Aplicación web cliente y servidor |
| T2 Objetivos de rendimiento | 1 | 3 | 3 | Venta rápida (RNF-05) |
| T3 Eficiencia para el usuario final | 1 | 5 | 5 | Uso en horas de alta afluencia |
| T4 Procesamiento interno complejo | 1 | 2 | 2 | Caja, vuelto y pagos combinados |
| T5 Código reutilizable | 1 | 2 | 2 | Un solo local |
| T6 Facilidad de instalación | 0,5 | 3 | 1,5 | Acceso por navegador |
| T7 Facilidad de uso | 0,5 | 5 | 2,5 | Personal con poca experiencia |
| T8 Portabilidad | 2 | 4 | 8 | Teléfono y portátil (RNF-02) |
| T9 Facilidad de cambio | 1 | 3 | 3 | Permisos y reglas pendientes |
| T10 Concurrencia | 1 | 3 | 3 | Hasta cuatro usuarios |
| T11 Seguridad especial | 1 | 3 | 3 | Roles, caja y datos personales |
| T12 Acceso directo de terceros | 1 | 0 | 0 | No existe |
| T13 Capacitación especial | 1 | 2 | 2 | Capacitación práctica corta |
| **TFactor** | | | **41** | |

| Factor del entorno | Peso | Calificación | Resultado | Justificación |
|---|:---:|:---:|:---:|---|
| E1 Familiaridad con el proceso de desarrollo | 1,5 | 3 | 4,5 | Experiencia académica |
| E2 Experiencia en el dominio | 0,5 | 3 | 1,5 | Cuatro entrevistas realizadas |
| E3 Experiencia en orientación a objetos | 1 | 3 | 3 | Cursos de programación |
| E4 Capacidad del analista líder | 0,5 | 3 | 1,5 | Intermedia |
| E5 Motivación | 1 | 4 | 4 | Alta |
| E6 Estabilidad de los requisitos | 2 | 2 | 4 | Preguntas pendientes (Q-06 a Q-20) |
| E7 Personal a medio tiempo | −1 | 5 | −5 | Todo el equipo estudia |
| E8 Dificultad del lenguaje | −1 | 2 | −2 | Python ya conocido |
| **EFactor** | | | **11,5** | |

- TCF = 0,6 + 0,01 × 41 = **1,010**
- ECF = 1,4 − 0,03 × 11,5 = **1,055**
- UCP = (145 + 6) × 1,010 × 1,055 = **160,9**
- Factores desfavorables: E6 y E7, es decir, 2, por lo que corresponden 20 horas por punto.
- Esfuerzo = 160,9 × 20 = **3.218 horas**

**d) Contraste y estimación adoptada.**

| Concepto | Horas |
|---|---:|
| EDT con PERT (esperado) | 2.590 |
| Puntos de Caso de Uso | 3.218 |
| Diferencia respecto de PERT | 24,2 % |
| **Estimación adoptada (más probable)** | **2.904** |
| Optimista (límite inferior de PERT) | 2.415 |
| Pesimista (Puntos de Caso de Uso) | 3.218 |

La diferencia está entre 15 % y 30 %, por lo que se revisaron los supuestos. PERT detalla tareas y Puntos de Caso de Uso incorpora las condiciones del equipo; se adopta el promedio y debe recalcularse cuando se cierren las preguntas pendientes.

**e) Duración.** Seis personas × 20 horas semanales **(S)** × 75 % de eficiencia = 90 horas efectivas por semana. 2.904 ÷ 90 = 32,3, es decir, **33 semanas**.

**f) Costo y precio.** El costo base incluye USD 1.200 de costos directos (equipos de prueba, servidor de desarrollo, internet y traslados) **(S)**.

| Concepto | Optimista | Más probable | Pesimista |
|---|---:|---:|---:|
| Horas | 2.415 | 2.904 | 3.218 |
| Tarifa por hora (USD) | 8 | 8 | 8 |
| Costo base (USD) | 20.520 | 24.432 | 26.944 |
| Contingencia del 10 % | 2.052 | 2.443 | 2.694 |
| Margen del 15 % sobre costo y contingencia | 3.386 | 4.031 | 4.446 |
| **Precio (USD)** | **25.958** | **30.906** | **34.084** |

#### 6.4.3 Costos de desarrollo (inversión, una sola vez)

| Concepto | A | B | C |
|---|---:|---:|---:|
| Análisis, diseño y programación o configuración | 30.906 | 320 | 480 |
| Equipos (UPS para el router y accesorios) | 150 | 90 | 90 |
| Migración de datos y conteo inicial | 100 | 128 | 128 |
| Capacitación inicial | 66 | 162 | 162 |
| **Total inversión (USD)** | **31.222** | **700** | **860** |

En A, el trabajo del equipo para migrar y capacitar ya está incluido en el precio; las dos últimas filas solo valoran el tiempo del personal del local.

#### 6.4.4 Costos de operación (cada año)

| Concepto | A | B | C |
|---|---:|---:|---:|
| Alojamiento o suscripciones | 262 | 655,50 | 336 |
| Servicios de terceros (mensajes, pagos, API) | 0 | 0 | 0 |
| Mantenimiento y soporte | 768 | 192 | 384 |
| **Total operación anual (USD)** | **1.030** | **847,50** | **720** |

#### 6.4.5 Beneficios tangibles (cada año)

| Beneficio | Fórmula | A | B | C |
|---|---|---:|---:|---:|
| Ventas recuperadas | USD 1.200 × reducción (70 %, 60 %, 35 %) | 840 | 720 | 420 |
| Menos compras urgentes | USD 1.440 × reducción (70 %, 60 %, 35 %) | 1.008 | 864 | 504 |
| Tiempo ahorrado | Horas al mes (40, 35, 15) × USD 2,75 × 12 | 1.320 | 1.155 | 495 |
| Menos faltantes de caja | USD 960 × reducción (75 %, 60 %, 30 %) | 720 | 576 | 288 |
| **Total beneficio anual (USD)** | | **3.888** | **3.315** | **1.707** |

El tiempo ahorrado solo se convierte en beneficio si se dedica a atender o a tareas que hoy se pagan o se dejan de hacer.

#### 6.4.6 Beneficios intangibles

Información oportuna para decidir los pedidos, menos discusiones por descuadres, mejor atención en horas de alta demanda y menor dependencia de la memoria del personal.

#### 6.4.7 Indicadores

| Indicador | A | B | C |
|---|---:|---:|---:|
| Beneficio neto anual (USD) | 2.858 | 2.467,50 | 987 |
| Período de recuperación (meses) | 131,1 | 3,4 | 10,5 |
| ROI a 5 años | −46,6 % | 235,7 % | 91,4 % |
| VAN al 10 % (USD) | −20.388 | 8.654 | 2.882 |
| **Puntaje económico (1–5)** | **2** | **5** | **4** |

- Período de recuperación = inversión ÷ beneficio neto anual × 12.
- ROI = (beneficio anual × 5 − costos totales) ÷ costos totales, donde los costos totales son la inversión más cinco años de operación.
- VAN = −inversión + beneficio neto anual × 3,790787.

A **no se recupera en cinco años** si se paga el desarrollo a precio de mercado. Su VAN sería cero con una inversión cercana a USD 10.834. Como escenario de sensibilidad, si el equipo la desarrolla como proyecto académico sin cobrar su trabajo ni los costos directos, la inversión del local sería de USD 316 y el VAN de unos USD 10.518. Este escenario requiere un acuerdo escrito sobre soporte, propiedad del código y continuidad.

### 6.5 Factibilidad legal

#### 6.5.1 Datos personales

El sistema tratará datos de clientes que requieran factura (cédula, dirección, teléfono y correo), datos de contacto de proveedores, cuentas de usuarios y registros de las operaciones de cada vendedor. No se prevé tratar datos sensibles.

Para todas las alternativas se debe informar la finalidad, identificar la base legal de cada tratamiento (y obtener consentimiento cuando corresponda), pedir solo los datos necesarios, permitir ejercer los derechos del titular y definir el plazo de conservación. El historial de ventas se conserva, pero los datos personales deben poder rectificarse o anonimizarse cuando proceda.

- **A:** el alojamiento previsto en EE. UU. implica transferencia internacional, cuyas condiciones deben verificarse conforme a la LOPDP. Se aplicarán HTTPS, contraseñas almacenadas con hash, permisos por rol, registro de auditoría y respaldo diario.
- **B:** revisar el acuerdo de tratamiento de datos de Loyverse, la ubicación de los servidores y la forma de exportar y eliminar datos.
- **C:** usar cuentas administradas por el negocio, verificación en dos pasos y ningún enlace público; verificar la ubicación de los datos.

#### 6.5.2 Licencias, contratos y propiedad

- **A:** verificar las licencias del framework y las bibliotecas, y acordar por escrito la propiedad del código y de los datos, la entrega de la documentación y el soporte.
- **B:** la suscripción da derecho de uso, no propiedad del software. Deben revisarse los términos de servicio, los cambios de precio y la exportación al terminar.
- **C:** revisar los términos de Google Workspace y mantener una copia exportable bajo control de la administradora.

#### 6.5.3 Normativa del sector

- Ley Orgánica de Protección de Datos Personales y su Reglamento General.
- Ley Orgánica de Salud, artículo 47: no entregar alcohol a menores de 18 años; se verifica en el mostrador.
- Reglamento de Comprobantes de Venta, Retención y Documentos Complementarios: el sistema registra la venta interna y **no emite** facturas ni notas de crédito ante el SRI. Las reglas de anulación interna (CU-14) quedan por aclarar.
- El descuento de faltantes al vendedor es una práctica informada por el negocio. No se automatizará y debe revisarse su conformidad con la normativa laboral.

#### 6.5.4 Resultado

| Alternativa | Puntaje (1–5) | Justificación |
|---|---|---|
| A | 4 | Permite diseñar roles, auditoría y exportación desde el inicio; falta resolver la transferencia internacional y el contrato. |
| B | 3 | Aceptable si el contrato y el acuerdo de datos son suficientes; depende del proveedor. |
| C | 2 | Mayor riesgo por archivos compartidos, permisos amplios y auditoría limitada. |

---

## 7. Matriz de análisis de factibilidad

### 7.1 Pesos de cada prueba

Los pesos se establecieron por las prioridades operativas y las comerciales de la Licoreria E35:
-Técnica(30%): Es la dimension de mayor peso ya que la solucion debe garantizar la seguridad por roles y la integridad transaccional y el uso real en telefonos y laptops
-Operativa(25%): En el negocio tiene mayores ventas en horas pico y el personal tiene poca experiencia son los sistemas complejos, si la herramineta propuesta no es agil no corrige los problemas PIECES volveran al ocupar papel como en actualmente
-Economica(20%): Licoreria E35 al ser un negocio pequeño la inversion inicial y el retorno de la inversion es importante para la posibilidad financiera dentro de 5 año
-Cronograma(15%): La fecha limite deseada es el 30 de septiembre del año 2027 ya que el sistema busca ser estable antes de la temporada alta de fin de año
-Legal(10%): Es indispensable cumplir la LOPDP y la normativa del SRI, ninguna de las alternativas planteadas emite facturacion electronica y el volumen de datos personales es manejable mediante controles basicos.

### 7.2 Filtro de requisitos eliminatorios

En la sección 5.2 se lograron identificar 7 requisitos que actuan cmo un filtro eliminatorio para la diferenciar las alternativas:

| Requisito eliminatorio | A | B | C |
|:---|:---:|:---:|:---:|
| RF-04: Impedir el borrado de productos y conservar el historial | Sí | Parcial (restringe al vendedor; el propietario sí puede eliminar) | Parcial (protección de rangos editable) |
| RF-12: Descontar las unidades una sola vez | Sí | Sí | Parcial (depende de fórmulas y evitar envíos duplicados) |
| RF-16: Cerrar caja cuando decida la administradora | Sí | Sí (mediante turnos) | Parcial (cierre manual) |
| RF-24: Solo el administrador cambia precios o da descuentos | Sí | Sí (con complemento de empleados) | Parcial (riesgo de edición manual) |
| RF-25: Pago combinado | Sí | Sí | Parcial (registro manual de cada importe) |
| RNF-02: Teléfono como equipo principal | Sí | Sí | Sí (con limitaciones para consultar hojas) |
| RN-02: Exigir factura de compra, salvo en el conteo inicial | Sí | Parcial (se controla por procedimiento) | Sí (campo obligatorio en formulario) |
| Resultado del filtro | Supera | Supera con condiciones (validar en prueba de 14 días) | Descartada (no garantiza integridad en 5 requisitos) |

### 7.3 Matriz ponderada

Los puntajes son tomados directamente de las pruebas de factibilidad en las secciones 6.1 a la 6.5 con la siguiente formula: $$\text{Puntaje ponderado} = \sum (\text{peso} \times \text{puntaje})$$

| Prueba | Peso | A | B | C |
|:---|:---:|:---:|:---:|:---:|
| Operativa | 25 % | 4 (1,00) | 3 (0,75) | 2 (0,50) |
| Técnica | 30 % | 4 (1,20) | 3 (0,90) | 2 (0,60) |
| Económica | 20 % | 2 (0,40) | 5 (1,00) | 4 (0,80) |
| Cronograma | 15 % | 3 (0,45) | 5 (0,75) | 5 (0,75) |
| Legal | 10 % | 4 (0,40) | 3 (0,30) | 2 (0,20) |
| **Total ponderado (sobre 5)** | 100 % | 3,45 | 3,70 | 2,85 |
| **Supera el filtro de eliminatorios** | — | Sí | Sí (condicional) | No (descartada) |

### 7.4 Análisis de sensibilidad

La diferencia entre las mejores alternaticas es de 0,25 puntos menor al umbral de 0.30 por lo que se van a evaluar dos escenarios adicionales:

1.Escenario 1 (prioridad estricta al ajuste funcional y control — Técnica 35 %, Operativa 30 %, Legal 15 %, Económica 10 %, Cronograma 10 %)
* **A:** $(4 \times 0,30) + (4 \times 0,35) + (2 \times 0,10) + (3 \times 0,10) + (4 \times 0,15) = \mathbf{3,70}$
* **B:** $(3 \times 0,30) + (3 \times 0,35) + (5 \times 0,10) + (5 \times 0,10) + (3 \times 0,15) = \mathbf{3,50}$
* **Resultado:** La recomendación cambia a favor de A cuando se prioriza el cumplimiento exacto de los requisitos por encima del costo y el plazo.

2. Escenario 2 (sensibilidad económica — desarrollo académico sin cobro de horas)

Como se calculó en la sección 6.4.7, si la alternativa A se desarrolla como proyecto académico sin cobrar el trabajo ni los costos directos (inversión local de USD 316 y VAN de USD 10.518), su puntaje económico subiría de 2 a 5.

Con los pesos originales, A pasaría a un puntaje total de **4,05 sobre 5** ($1,00 + 1,20 + 1,00 + 0,45 + 0,40$), superando claramente a B (**3,70**).

## 8. Propuesta del sistema

### 8.1 Alternativa recomendada

Se recomienda la **Alternativa A: sistema web a medida (Inventario E35)**, desarrollado por el Grupo N.º 1 y accesible desde teléfono y portátil. Es la única opción que cubre los 15 casos de uso especificados, incluidas las necesidades propias del negocio que surgieron en las entrevistas: cierre de caja diario, pagos, justificación de gastos, separación entre gastos de insumos y compras de mercadería, y devoluciones con autorización. 

Se descartó la **Alternativa B (software comercial de punto de venta)** porque [resultado de la prueba]: su modelo de caja diaria y de permisos no se ajusta a las reglas del negocio (RN-10, RN-11) y genera un costo de licencia recurrente. Se descartó la **Alternativa C (mejorar el registro manual con hojas de cálculo)** porque [resultado de la prueba]: no descuenta el stock en tiempo real, no controla permisos por rol y mantiene los problemas que dieron origen al proyecto (ventas no anotadas, gastos registrados de memoria y cierres de caja sin respaldo).


### 8.2 Condiciones para el éxito

- **Resoluciones de la administradora:** resolver Q-06 (permisos del vendedor), Q-07 (facturación con el SRI), Q-08 (anulaciones), Q-12 (fondo de caja), Q-14 (crédito), Q-15 (fórmula de precio y utilidad) y Q-18 (devoluciones de clientes) antes de empezar la fase 3.
- **Inventario inicial:** hacer un conteo físico completo, por unidades, antes de la puesta en marcha.
- **Equipos y conexión:** al menos un teléfono o portátil en el local y conexión a internet estable, porque el sistema es web.
- **Capacitación:** una sesión para la administradora y otra para las tres vendedoras, con una guía corta de uso.
- **Compromiso de uso:** registrar todas las ventas y gastos en el sistema desde el primer día, sin mantener el cuaderno en paralelo después del período de transición.
- **Acuerdo de entrega:** el código, las credenciales y el acceso al hosting quedan a nombre del negocio. Debe acordarse por escrito quién da mantenimiento cuando termine el semestre.
- **Respaldos:** una copia automática de la base de datos al menos una vez al día.

### 8.3 Plan de implementación por fases

| Fase | Entregables y requisitos que cubre | Semana de inicio | Semana de fin |
|---|---|---|---|
| 1 | Acceso y catálogo: inicio de sesión, usuarios y permisos, productos y categorías, inventario inicial. |
| 2 | Inventario y compras: consulta de stock con alertas, compras al contado o a crédito, contactos, bajas y devoluciones a proveedor. |
| 3 | Ventas y caja: ventas con pagos combinados y vuelto, gastos, cierre por jornada, anulaciones y devoluciones de clientes. |
| 4 | Reportes y exportación a PDF y Excel, incluido el reporte de compras para el contador. |
| 5 | Pruebas de aceptación con la representante, capacitación, carga del inventario inicial y puesta en marcha. |


### 8.4 Riesgos y mitigación

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| Las decisiones pendientes no se resuelven a tiempo | Media | Alto | Agendar una reunión de validación antes de la semana 7; dejar los permisos configurables por rol |
| Se exige facturación electrónica integrada con el SRI | Media | Alto | Mantener la facturación en el portal del SRI como proceso externo; evaluar la integración como una fase posterior |
| Fallas o cortes de internet en el local | Media | Alto | Usar plan de datos móviles de respaldo; aplicar un procedimiento de contingencia en papel y registrar después |
| Las vendedoras no registran ventas en días de alta afluencia | Media | Alto | Pantalla de venta rápida con búsqueda por código o nombre; capacitación práctica; revisión diaria en el cierre de caja |
| Inventario inicial mal contado o mal cargado | Media | Medio | Conteo por categorías con doble verificación; ajustes posteriores justificados |
| Pérdida de datos | Baja | Alto | Respaldos diarios automáticos y una prueba de restauración antes de la puesta en marcha |
| El equipo no está disponible para mantenimiento después del semestre | Alta | Medio | Entregar el código documentado, un manual técnico y un acuerdo escrito de soporte |
| Error en el cálculo de precios o utilidad | Media | Medio | Definir la fórmula con la representante y validarla con casos reales antes de la fase 3 |


### 8.5 Decisión solicitada

Se solicita a la representante del negocio, Caterine Parreño, que apruebe:

1. La Alternativa A como solución, con el plan de cinco fases (13 semanas).
2. Un presupuesto de operación de [USD X al año] para hosting, dominio y respaldos. El desarrollo no tiene costo, porque es un proyecto académico.
3. Su disponibilidad para dos reuniones de validación: una antes de la semana 7, para resolver las preguntas pendientes, y otra en la semana 12, para las pruebas de aceptación.

Se pide la aprobación hasta el [20/12/2026], para iniciar la fase 1 en la semana siguiente.


## 9. Trazabilidad

> **Qué recopilar.** Relacionen cada requisito clave con las pruebas y secciones donde se usó para evaluar las alternativas.

| Requisito | Pruebas en que se evaluó | Secciones |
|---|---|---|
| [RF-01] | [operativa, técnica] | [6.1, 6.2] |

---

## 10. Declaración de uso de inteligencia artificial

> **Qué recopilar.** Nivel de uso autorizado para esta actividad: **N3** (evaluación crítica de propuestas, comparación de soluciones, verificación de información técnica). Completen una fila por cada uso de Microsoft Copilot.

| Para qué se usó | Prompt empleado | Resultado obtenido | Análisis y aporte propio |
|---|---|---|---|
| | | | |

---

## Referencias

> **Qué recopilar.** Usen formato APA 7. Incluyan la bibliografía del sílabo, las normas y las fuentes de precios con su fecha de consulta.

- Karner, G. (1993). *Resource estimation for Objectory projects*. Objective Systems SF AB.
- McConnell, S. (2006). *Software estimation: Demystifying the black art*. Microsoft Press.
- Baca Urbina, G. (2016). *Proyectos de sistemas de información*. Grupo Editorial Patria.
- ISO/IEC/IEEE. (2018). *ISO/IEC/IEEE 29148:2018 Systems and software engineering – Life cycle processes – Requirements engineering*.
- Ley Orgánica de Protección de Datos Personales. (2021). Registro Oficial Suplemento 459, 26 de mayo de 2021.
- Reglamento General a la Ley Orgánica de Protección de Datos Personales. (2023). Decreto Ejecutivo 904, Registro Oficial Suplemento 435, 13 de noviembre de 2023.
- [Otras referencias.]

---

## Anexo A. Cálculos económicos detallados

[Procedimiento de cada indicador, año por año.]

## Anexo B. Evidencias

[Cotizaciones, capturas de precios con fecha, notas de entrevistas, resultados de la prueba de concepto.]

---

## Lista de verificación antes de entregar

- [ ] Hay al menos tres alternativas reales y de naturaleza distinta.
- [ ] Cada puntaje tiene una justificación que cita requisitos, cifras o evidencias.
- [ ] La prueba técnica cubre las siete dimensiones e incluye infraestructura y perfil del equipo.
- [ ] El costo de desarrollo se estimó con EDT con PERT y Puntos de Caso de Uso, se contrastó y se presenta como rango.
- [ ] Cada cifra económica tiene su supuesto y su fuente.
- [ ] Se calcularon recuperación, ROI y VAN para las tres alternativas.
- [ ] Los pesos se fijaron y justificaron antes de calificar.
- [ ] Se aplicó el filtro de requisitos eliminatorios.
- [ ] La prueba legal identifica qué datos personales se tratan y dónde se almacenan.
- [ ] El resumen ejecutivo cabe en una página y termina con una decisión concreta.
- [ ] Se citan las normas en el texto y en las referencias.
- [ ] Se completó la declaración de uso de IA.
- [ ] Se eliminaron todos los bloques de instrucciones y los textos entre corchetes.
