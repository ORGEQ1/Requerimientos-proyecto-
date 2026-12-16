# Documento de casos de uso y modelado de procesos v0.3

**Carrera de Sistemas de Información**

| Campo | Información |
|---|---|
| Asignatura | Ingeniería de Requerimientos |
| Proyecto | Inventario E35 - Licorería E35 (Riobamba, Ecuador) |
| Equipo | Equipo N.º 1 |
| Integrantes | Gabriel Guambo - SCRUM Master<br>Naomi Vallejo - Tester / Product Owner<br>Katherine Santamaria - Backend<br>Paula Camacho - Frontend<br>Misael Quishpe - Full Stack<br>Doménica Viscarra - Diseñadora UX/UI<br>Alex Mora - Stakeholder |
| Stakeholder principal | Caterine Parreño / Administradora del negocio |
| Documento base | Equipo1_CasosUso_Procesos_v0.2.pdf |
| Fuentes | Entrevistas 1, 2, 3 y 4 |
| Fecha de actualización | 15/12/2026 |
| Estado | Actualizado a partir de entrevistas. Nuevos flujos y decisiones pendientes de validación final. |

Esta versión conserva la numeración CU-01 a CU-11 y PR-01 a PR-11. Incorpora cuatro casos y procesos para cubrir necesidades que estaban ausentes o incompletas.

# 1. Control de versiones

| Versión   | Fecha    | Descripción                                                                                     |
|-------------|------------|---------------------------------------------------------------------------------------------------|
| 0.1         | 16/10/2026 | Requisitos iniciales; antecedente citado por el documento base.                                   |
| 0.2         | 18/11/2026 | Once casos de uso y once procesos; documento recibido.                                            |
| 0.3         | 15/12/2026 | Actualización con cuatro entrevistas; 15 casos, 15 procesos, trazabilidad y pendientes depurados. |

# 2. Relación con los requisitos y fuentes

El objetivo es describir el comportamiento esperado del sistema y los procesos apoyados por él. Se conserva la estructura temática del documento base. Los identificadores RF existentes se mantienen; los nuevos RF-25 a RF-36 se proponen para sincronizar con el documento de requisitos, que no fue aportado por separado.

| Fuente                      | Contenido utilizado                                                                                  |
|-------------------------------|--------------------------------------------------------------------------------------------------------|
| E1 - Entrevista_1.md, pp. 1-7 | Problemas de inventario, caja manual, recepción, reposición y rotación.                                |
| E2 - Entrevista_2.md, pp. 1-6 | Validación de requisitos, categorías, conservación del historial, caja, permisos e inventario inicial. |
| E3 - Entrevista_3.md, pp. 1-6 | Pagos combinados, vuelto, jornadas, denominaciones, devoluciones y último costo.                       |
| E4 - Entrevista_4.md, pp. 1-8 | Factura de compra, unidades, crédito, reportes, validación de procesos y acuerdo final de roles.       |

Las páginas citadas son las secciones «Página» de las transcripciones. E4 se toma como la aclaración más reciente cuando modifica expresamente una decisión anterior. Una aprobación general del proceso no resuelve por sí sola detalles contradictorios.

## 2.1 Alcance y estado de validación

Se modelan administración, inventario, compras, ventas, contactos, caja y reportes. Los procesos originales fueron revisados verbalmente en E4; esta redacción y los flujos añadidos requieren revisión del equipo y de la representante. No se declara aprobada íntegramente la versión 0.3.

No se incorpora como acordada la integración automática con SRI, WhatsApp, bancos o pasarelas. La facturación actual en el portal del SRI es un proceso externo descrito en E4, p. 3. Las afirmaciones tributarias de E2 se conservan como temas por aclarar, no como normativa verificada.

# 3. Actores y permisos

| ID          | Rol         | Participación                                                                                     |
|---------------|---------------|-----------------------------------------------------------------------------------------------------|
| AC-01         | Administrador | Opera todos los módulos; configura y autoriza cambios.                                              |
| AC-02         | Vendedor      | Registra ventas y consulta inventario. Otros permisos tienen contradicciones pendientes.            |
| AC-03         | Proveedor     | Participante del negocio: entrega productos y documentos. No se confirmó acceso directo al sistema. |
| AC-04         | Cliente       | Participante del negocio: solicita productos, paga o devuelve. No se confirmó acceso directo.       |
| AC-05         | SRI           | Sistema externo usado actualmente por separado; integración fuera del alcance confirmado.           |
| Sin nuevo rol | Contador      | Recibe reporte de compras. E4, p. 8 descarta la necesidad de acceso propio.                         |

En los diagramas UML se incluyen únicamente los dos actores con interacción directa confirmada. Cliente y proveedor siguen siendo participantes de los procesos de negocio; no se inventan interfaces externas. Se conserva AC-05 como referencia de trazabilidad, sin conectarlo al sistema propuesto.

| Operación                               | Administrador          | Vendedor                         |
|-------------------------------------------|--------------------------|------------------------------------|
| Iniciar sesión, consultar stock y vender  | Sí                       | Sí                                 |
| Usuarios, productos, categorías y precios | Sí                       | No                                 |
| Compras, bajas y ajustes                  | Sí                       | No confirmado; base: administrador |
| Gestionar proveedores                     | Sí                       | No confirmado                      |
| Registrar/editar clientes                 | Sí                       | Por aclarar (Q-06)                 |
| Registrar gastos y cerrar caja            | Sí                       | Por aclarar (Q-06)                 |
| Generar reportes                          | Sí                       | Por aclarar (Q-06)                 |
| Anular y autorizar devoluciones           | Propuesta / autorización | No sin autorización confirmada     |

Se prevén una cuenta administradora y tres vendedoras (E2, p. 5). Esto describe la dotación informada; no demuestra un límite técnico obligatorio de cuatro cuentas. La asignación final de permisos debe resolver Q-06 y Q-20.

# 4. Catálogo de casos de uso

| ID   | Caso de uso                          | Actor   | Proceso   |
|--------|----------------------------------------|-----------|-------------|
| CU-01  | Iniciar sesión                         | A / V     | PR-01       |
| CU-02  | Gestionar usuarios y permisos          | A         | PR-11       |
| CU-03  | Gestionar productos                    | A         | PR-06       |
| CU-04  | Consultar stock                        | A / V     | PR-09       |
| CU-05  | Registrar compra                       | A         | PR-03       |
| CU-06  | Registrar baja de inventario           | A         | PR-07       |
| CU-07  | Gestionar contactos                    | A\*       | PR-04       |
| CU-08  | Registrar venta                        | A / V     | PR-02       |
| CU-09  | Registrar gasto de caja                | A\*       | PR-08       |
| CU-10  | Realizar cierre de caja                | A\*       | PR-05       |
| CU-11  | Generar reportes                       | A         | PR-10       |
| CU-12  | Registrar inventario inicial y ajustes | A         | PR-12       |
| CU-13  | Registrar devolución a proveedor       | A         | PR-13       |
| CU-14  | Anular venta registrada                | A\*       | PR-14       |
| CU-15  | Registrar devolución de cliente        | A\*       | PR-15       |

A = Administrador; V = Vendedor; \* = permisos o autorización por aclarar. La participación precisa y las precondiciones se detallan en cada ficha. Los casos CU-12 a CU-15 son nuevos; CU-14 separa la anulación que antes estaba mezclada con registrar una venta.

## 4.1 Criterios comunes

Todos los casos exigen permiso para la acción. Las operaciones conservan historial y responsable. Las confirmaciones de venta, compra o devolución deben mantener consistencia entre el documento y sus movimientos; no deben duplicar stock ni caja.

La prioridad sugerida es alta para acceso, catálogo, consulta, compras, ventas, caja e inventario inicial; media para bajas, contactos, reportes y devoluciones. Es una propuesta del equipo, no una nueva aprobación de la stakeholder. No se fijan frecuencias numéricas sin evidencia.

# 5. Diagrama de casos de uso

## 5.1 Acceso, administración e inventario

![Diagrama de casos de uso: acceso, administración e inventario](figuras/uc_5-1_acceso_administracion_inventario.png)

Las elipses representan objetivos del usuario; las líneas continuas son asociaciones. El rectángulo delimita Inventario E35. Se omiten relaciones include/extend porque no son necesarias para expresar estos objetivos; los flujos explican sus dependencias.

Las asociaciones del administrador con anulación y devoluciones describen la propuesta sujeta a Q-08 y Q-18. Los permisos adicionales del vendedor no se representan como confirmados. El inicio de sesión es precondición de las operaciones, no una inclusión repetida dentro de cada caso.

## 5.2 Operación y caja

![Diagrama de casos de uso: operación y caja](figuras/uc_5-2_operacion_caja.png)

Las elipses representan objetivos del usuario; las líneas continuas son asociaciones. El rectángulo delimita Inventario E35. Se omiten relaciones include/extend porque no son necesarias para expresar estos objetivos; los flujos explican sus dependencias.

Las asociaciones del administrador con anulación y devoluciones describen la propuesta sujeta a Q-08 y Q-18. Los permisos adicionales del vendedor no se representan como confirmados. El inicio de sesión es precondición de las operaciones, no una inclusión repetida dentro de cada caso.

## 5.3 Reportes y correcciones

![Diagrama de casos de uso: reportes y correcciones](figuras/uc_5-3_reportes_correcciones.png)

Las elipses representan objetivos del usuario; las líneas continuas son asociaciones. El rectángulo delimita Inventario E35. Se omiten relaciones include/extend porque no son necesarias para expresar estos objetivos; los flujos explican sus dependencias.

Las asociaciones del administrador con anulación y devoluciones describen la propuesta sujeta a Q-08 y Q-18. Los permisos adicionales del vendedor no se representan como confirmados. El inicio de sesión es precondición de las operaciones, no una inclusión repetida dentro de cada caso.

# 6. Especificación de casos de uso

## CU-01 - Iniciar sesión

| Campo              | Detalle                                                       |
|----------------------|-----------------------------------------------------------------|
| Actor                | Administrador / Vendedor                                        |
| Objetivo             | Acceder a las funciones autorizadas mediante una cuenta activa. |
| Requisitos / proceso | RF-21 / PR-01                                                   |
| Precondiciones       | Cuenta registrada y conexión a internet.                        |
| Disparador           | El usuario abre el sistema.                                     |
| Evidencia            | E2, pp. 4-5; E4, p. 4                                           |

### Flujo principal

| Paso   | Actor                       | Sistema                                                                        |
|----------|-------------------------------|----------------------------------------------------------------------------------|
| 1        | Abre la aplicación.           | Presenta el formulario de acceso.                                                |
| 2        | Ingresa usuario y contraseña. | Verifica las credenciales y el estado de la cuenta.                              |
| 3        | Solicita ingresar.            | Carga el rol y los permisos; muestra el inicio con resumen y accesos permitidos. |

### Alternativas y excepciones

A1 (paso 3): si es vendedor, se muestran ventas y consulta de inventario; otras funciones dependen de permisos confirmados.

E1 (paso 2): credenciales incorrectas: informa el error y permite corregir.

E2 (paso 2): cuenta inactiva: deniega acceso.

**Postcondición:** Sesión activa; no se modifican existencias ni caja.

**Pendientes:** Q-11: bloqueo, recuperación de contraseña y política de intentos. No se presume un límite de tres intentos.

**Estado:** Base respaldada por entrevistas; redacción actualizada pendiente de revisión.

## CU-02 - Gestionar usuarios y permisos

| Campo              | Detalle                                                             |
|----------------------|-----------------------------------------------------------------------|
| Actor                | Administrador                                                         |
| Objetivo             | Crear, actualizar y deshabilitar cuentas conservando sus operaciones. |
| Requisitos / proceso | RF-14, RF-23 / PR-11                                                  |
| Precondiciones       | Administrador autenticado.                                            |
| Disparador           | Se incorpora un usuario o cambia su acceso.                           |
| Evidencia            | E2, p. 5; E4, pp. 7-8                                                 |

### Flujo principal

| Paso   | Actor                                     | Sistema                                       |
|----------|---------------------------------------------|-------------------------------------------------|
| 1        | Selecciona crear usuario.                   | Presenta los datos de la cuenta.                |
| 2        | Ingresa nombre, usuario y credenciales.     | Comprueba datos obligatorios y usuario único.   |
| 3        | Asigna Administrador o Vendedor y permisos. | Valida la configuración del rol.                |
| 4        | Confirma.                                   | Guarda la cuenta activa y confirma el registro. |

### Alternativas y excepciones

A1 (paso 1): selecciona una cuenta existente; modifica sus datos o permisos y confirma.

A2 (paso 1): deshabilita la cuenta; se conserva su historial.

E1 (paso 2): usuario duplicado o datos incompletos: solicita corrección.

E2: usuario sin permiso de administración: deniega la operación.

**Postcondición:** Cuenta creada, modificada o inhabilitada con historial conservado.

**Pendientes:** Q-20: confirmar si cuatro cuentas es un límite o solo la dotación inicial. El contador no tendrá rol propio.

**Estado:** Base respaldada por entrevistas; redacción actualizada pendiente de revisión.

## CU-03 - Gestionar productos

| Campo              | Detalle                                                          |
|----------------------|--------------------------------------------------------------------|
| Actor                | Administrador                                                      |
| Objetivo             | Mantener el catálogo, su categoría, precio público y stock mínimo. |
| Requisitos / proceso | RF-02, RF-03, RF-04, RF-06, RF-07, RF-08; RF-32, RF-36 / PR-06     |
| Precondiciones       | Administrador autenticado.                                         |
| Disparador           | Se incorpora un producto o cambia su información.                  |
| Evidencia            | E2, p. 1; E3, pp. 1 y 4-5; E4, pp. 1-2 y 5-6                       |

### Flujo principal

| Paso   | Actor                                                                           | Sistema                                                                      |
|----------|-----------------------------------------------------------------------------------|--------------------------------------------------------------------------------|
| 1        | Selecciona crear producto.                                                        | Muestra el formulario.                                                         |
| 2        | Ingresa código interno, nombre, categoría, costo, precio de venta y stock mínimo. | Valida código único, categoría obligatoria y valores válidos.                  |
| 3        | Revisa el precio público; añade código de barras si existe.                       | Presenta los datos y, si está configurado, el cálculo de precio para revisión. |
| 4        | Confirma.                                                                         | Guarda el producto y conserva la trazabilidad de cambios.                      |

### Alternativas y excepciones

A1 (paso 1): edita datos o desactiva un producto; no borra su historial, tenga o no movimientos.

A2 (paso 2): crea la categoría faltante y continúa.

A3 (paso 3): solo el administrador puede ajustar excepcionalmente el precio de una venta.

E1 (paso 2): código duplicado, categoría ausente o valores inválidos: no guarda.

E2: intento de eliminación permanente o edición por vendedor: deniega.

**Postcondición:** Catálogo actualizado. La creación del producto no duplica una entrada de stock: esta se registra por compra o inventario inicial.

**Pendientes:** Q-15: fórmula de margen, impuestos y actualización del precio de venta. No usar «costo + margen + IVA» sin definir bases y porcentajes.

**Estado:** Base respaldada por entrevistas; redacción actualizada pendiente de revisión.

## CU-04 - Consultar stock

| Campo              | Detalle                                                              |
|----------------------|------------------------------------------------------------------------|
| Actor                | Administrador / Vendedor                                               |
| Objetivo             | Consultar existencias por unidad e identificar productos para reponer. |
| Requisitos / proceso | RF-01, RF-09; RF-35 / PR-09                                            |
| Precondiciones       | Usuario autenticado con permiso de consulta.                           |
| Disparador           | Consulta de disponibilidad o revisión de reposición.                   |
| Evidencia            | E1, pp. 1-4; E2, pp. 4-5; E4, pp. 2 y 6                                |

### Flujo principal

| Paso   | Actor                                                                      | Sistema                                                                             |
|----------|------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| 1        | Abre inventario.                                                             | Presenta productos y existencias.                                                     |
| 2        | Busca por nombre, código interno o categoría; usa barras si está disponible. | Filtra coincidencias.                                                                 |
| 3        | Selecciona un producto.                                                      | Muestra stock actual, mínimo y precio público.                                        |
| 4        | Revisa el resultado.                                                         | Resalta stock igual o menor al mínimo y muestra aviso de reposición al administrador. |

### Alternativas y excepciones

A1 (paso 4): con stock superior al mínimo, presenta la consulta sin aviso.

E1 (paso 2): sin coincidencias: informa que no se encontraron productos.

**Postcondición:** Información consultada sin alterar inventario.

**Pendientes:** Q-16: lector de barras opcional y canal adicional de notificación; no se presume envío automático por WhatsApp.

**Estado:** Base respaldada por entrevistas; redacción actualizada pendiente de revisión.

## CU-05 - Registrar compra

| Campo              | Detalle                                                               |
|----------------------|-------------------------------------------------------------------------|
| Actor                | Administrador                                                           |
| Objetivo             | Registrar mercadería recibida y la factura de su proveedor.             |
| Requisitos / proceso | RF-11; RF-32, RF-33 / PR-03                                             |
| Precondiciones       | Administrador autenticado; productos identificados; factura disponible. |
| Disparador           | Recepción de mercadería.                                                |
| Evidencia            | E1, pp. 5-6; E2, p. 2; E3, pp. 4-5; E4, pp. 1-2 y 5                     |

### Flujo principal

| Paso   | Actor                                                      | Sistema                                                               |
|----------|--------------------------------------------------------------|-------------------------------------------------------------------------|
| 1        | Selecciona el proveedor e ingresa fecha y número de factura. | Carga el proveedor y datos de compra.                                   |
| 2        | Ingresa productos, cantidades en unidades y costos.          | Sugiere el último costo; calcula los importes.                          |
| 3        | Selecciona compra al contado o a crédito.                    | Registra la condición; si hay pago, solicita método y origen de fondos. |
| 4        | Coteja factura y mercadería aceptada; confirma.              | Registra compra y entradas; aumenta stock y actualiza el último costo.  |
| 5        | Revisa la confirmación.                                      | Vincula el pago de caja, si corresponde, sin duplicar el egreso.        |

### Alternativas y excepciones

A1 (paso 1): proveedor no registrado: completa CU-07 y retoma la compra.

A2 (paso 2): cajas o javas: ingresa su equivalente en unidades; conversión automática no acordada.

A3 (paso 3): a crédito: registra la condición sin asumir un desembolso inmediato.

E1 (paso 4): discrepancia o mercadería defectuosa: corrige o gestiona el cambio con el proveedor antes de confirmar.

E2 (paso 2): cantidades o costos inválidos: no registra.

**Postcondición:** Compra y entradas vinculadas; último costo actualizado. Pago y entrada de stock son efectos distintos.

**Pendientes:** Q-14: vencimientos, abonos y saldo de crédito. Q-15: efecto del costo en el precio público. Control de factura duplicada propuesto para revisión.

**Estado:** Base respaldada por entrevistas; redacción actualizada pendiente de revisión.

## CU-06 - Registrar baja de inventario

| Campo              | Detalle                                                       |
|----------------------|-----------------------------------------------------------------|
| Actor                | Administrador                                                   |
| Objetivo             | Descontar unidades por pérdida, rotura o deterioro, con motivo. |
| Requisitos / proceso | RF-12, RF-22 / PR-07                                            |
| Precondiciones       | Administrador autenticado; producto con stock.                  |
| Disparador           | Se detecta una pérdida o producto no vendible.                  |
| Evidencia            | E2, pp. 2 y 4; E3, pp. 2 y 4; E4, p. 6                          |

### Flujo principal

| Paso   | Actor                                  | Sistema                                                       |
|----------|------------------------------------------|-----------------------------------------------------------------|
| 1        | Busca el producto.                       | Muestra existencias.                                            |
| 2        | Indica motivo, cantidad y justificación. | Valida cantidad positiva, no superior al stock, y motivo.       |
| 3        | Confirma la baja.                        | Registra salida con responsable y fecha; descuenta existencias. |
| 4        | Consulta el resultado.                   | Confirma y actualiza el aviso de stock mínimo, si corresponde.  |

### Alternativas y excepciones

A1 (paso 2): consumo interno de mercadería: documentar el motivo y aplicar solo cuando se confirme la política en Q-17.

E1 (paso 2): cantidad excesiva o motivo vacío: solicita corregir y no descuenta.

**Postcondición:** Baja trazable en movimientos y reportes; no se registra como una venta.

**Pendientes:** Q-17: distinguir consumo de mercadería de gastos de insumos.

**Estado:** Base respaldada por entrevistas; redacción actualizada pendiente de revisión.

## CU-07 - Gestionar contactos

| Campo              | Detalle                                                        |
|----------------------|------------------------------------------------------------------|
| Actor                | Administrador; Vendedor solo dentro de permisos por confirmar    |
| Objetivo             | Gestionar clientes y proveedores necesarios en ventas y compras. |
| Requisitos / proceso | RF-24 / PR-04                                                    |
| Precondiciones       | Usuario autenticado y autorizado para la acción.                 |
| Disparador           | Se requiere un contacto nuevo o actualizar sus datos.            |
| Evidencia            | E3, pp. 4 y 6; E4, pp. 1, 3 y 5                                  |

### Flujo principal

| Paso   | Actor                                                                | Sistema                                                               |
|----------|------------------------------------------------------------------------|-------------------------------------------------------------------------|
| 1        | Busca por identificación o nombre.                                     | Muestra coincidencias para evitar duplicados.                           |
| 2        | Selecciona nuevo contacto e indica cliente o proveedor.                | Muestra campos de identificación, nombre, dirección, teléfono y correo. |
| 3        | Completa los datos; en proveedores añade las categorías suministradas. | Valida datos y duplicidad.                                              |
| 4        | Confirma.                                                              | Guarda el contacto y lo deja disponible para la operación.              |

### Alternativas y excepciones

A1 (paso 1): existente: consulta; administrador puede editar o deshabilitar conservando historial.

A2 (paso 3): un producto tiene varios proveedores; la compra conserva el proveedor real de cada factura.

E1 (paso 3): identificación duplicada o datos requeridos ausentes: pide corregir.

E2: acción no autorizada: deniega.

**Postcondición:** Contacto registrado o actualizado sin duplicar registros.

**Pendientes:** Q-06: creación/edición de clientes por vendedor. Q-10: uso de consumidor final y campos obligatorios según operación.

**Estado:** Base respaldada por entrevistas; redacción actualizada pendiente de revisión.

## CU-08 - Registrar venta

| Campo              | Detalle                                                              |
|----------------------|------------------------------------------------------------------------|
| Actor                | Vendedor / Administrador                                               |
| Objetivo             | Registrar productos vendidos, distribución del pago y salida de stock. |
| Requisitos / proceso | RF-15, RF-18; RF-28, RF-29, RF-30, RF-36 / PR-02                       |
| Precondiciones       | Sesión activa; productos disponibles; permisos de venta.               |
| Disparador           | El cliente solicita productos.                                         |
| Evidencia            | E2, pp. 2-3; E3, pp. 1 y 3; E4, p. 4                                   |

### Flujo principal

| Paso   | Actor                                                       | Sistema                                                                                 |
|----------|---------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| 1        | Selecciona cliente o inicia su registro.                      | Carga sus datos; verifica la caja vigente o prepara la siguiente según CU-10.             |
| 2        | Agrega productos y cantidades.                                | Valida stock y calcula total con precios autorizados.                                     |
| 3        | Distribuye el pago entre efectivo, transferencia y/o tarjeta. | Comprueba que los importes aplicados cubran el total.                                     |
| 4        | Ingresa efectivo entregado cuando exista pago en efectivo.    | Calcula vuelto = efectivo entregado menos importe aplicado en efectivo.                   |
| 5        | Confirma el cobro y la venta.                                 | Registra venta, pagos, salida y caja de forma consistente; descuenta stock.               |
| 6        | Entrega productos y comprobante.                              | Presenta el registro para consulta; la emisión fiscal sigue el alcance pendiente de Q-07. |

### Alternativas y excepciones

A1 (paso 3): pago por un solo método; no requiere división.

A2 (paso 2): administrador ajusta precio en caso especial; vendedor no puede hacerlo.

A3 (paso 3): venta a crédito mencionada en E2: no se confunde con tarjeta; requiere definir Q-14.

A4 (paso 2): cliente cambia cantidades antes de confirmar; se recalcula.

E1 (pasos 2-5): stock insuficiente o pago inconsistente: no confirma.

E2: cancelación antes de confirmar: no afecta caja ni stock. Venta confirmada se trata en CU-14 o CU-15.

**Postcondición:** Venta y pagos registrados en una jornada; stock descontado una sola vez.

**Pendientes:** Q-07: integración fiscal. Q-10: consumidor final. Q-14: venta a crédito. Apertura automática sujeta a configuración de fondo (Q-12).

**Estado:** Base respaldada por entrevistas; redacción actualizada pendiente de revisión.

## CU-09 - Registrar gasto de caja

| Campo              | Detalle                                                                                    |
|----------------------|----------------------------------------------------------------------------------------------|
| Actor                | Administrador; Vendedor por confirmar                                                        |
| Objetivo             | Registrar salidas de efectivo y distinguir gasto, pago de compra y movimiento de inventario. |
| Requisitos / proceso | RF-19 / PR-08                                                                                |
| Precondiciones       | Usuario autorizado; caja abierta y saldo disponible.                                         |
| Disparador           | Se paga un gasto o se retira dinero de caja.                                                 |
| Evidencia            | E2, pp. 3-4; E3, p. 2; E4, p. 6                                                              |

### Flujo principal

| Paso   | Actor                                              | Sistema                                                             |
|----------|------------------------------------------------------|-----------------------------------------------------------------------|
| 1        | Ingresa monto, concepto y comprobante disponible.    | Solicita tipo de salida y caja.                                       |
| 2        | Clasifica el gasto o selecciona la compra vinculada. | Valida monto positivo y efectivo suficiente.                          |
| 3        | Confirma.                                            | Registra un único egreso con fecha y responsable; descuenta efectivo. |
| 4        | Revisa el registro.                                  | Presenta detalle y vínculo con la compra, si existe.                  |

### Alternativas y excepciones

A1 (paso 2): fundas, vasos o limpieza: gasto sin entrada al inventario de venta.

A2 (paso 2): pago de mercadería: vincula CU-05; la entrada de stock se genera allí una sola vez.

A3: consumo interno de existencias: requiere movimiento documentado; no se presume una salida de dinero adicional.

E1 (paso 2): monto inválido o saldo insuficiente: no registra.

E2: pago de compra ya registrado: propuesta de control para impedir duplicación.

**Postcondición:** Caja actualizada; insumos de uso interno no incrementan stock vendible.

**Pendientes:** Q-06: permiso del vendedor. Q-17: conciliación entre E2 y el proceso de gasto aceptado en E4.

**Estado:** Base respaldada por entrevistas; redacción actualizada pendiente de revisión.

## CU-10 - Realizar cierre de caja

| Campo              | Detalle                                                             |
|----------------------|-----------------------------------------------------------------------|
| Actor                | Administrador; participación del Vendedor por confirmar               |
| Objetivo             | Cerrar la jornada y comparar efectivo esperado con efectivo contado.  |
| Requisitos / proceso | RF-20, RF-18; RF-30, RF-31 / PR-05                                    |
| Precondiciones       | Caja abierta; usuario autorizado. La jornada puede cruzar medianoche. |
| Disparador           | La persona responsable decide cerrar la jornada.                      |
| Evidencia            | E1, pp. 1-2; E3, pp. 1-3; E4, p. 5                                    |

### Flujo principal

| Paso   | Actor                                                    | Sistema                                                                        |
|----------|------------------------------------------------------------|----------------------------------------------------------------------------------|
| 1        | Selecciona la caja vigente.                                | Recupera movimientos desde su apertura hasta el corte, aunque cambie la fecha.   |
| 2        | Revisa fondo, ventas y egresos.                            | Separa efectivo, transferencias y tarjetas; calcula efectivo esperado.           |
| 3        | Ingresa cantidades de billetes y monedas por denominación. | Calcula efectivo contado y diferencia respecto del esperado.                     |
| 4        | Anota observaciones y confirma.                            | Guarda cierre, responsable, período, conteo y diferencia; genera reporte.        |
| 5        | Realiza la siguiente venta cuando corresponda.             | Abre la nueva caja automáticamente con el fondo configurado, que puede ser cero. |

### Alternativas y excepciones

A1 (paso 3): diferencia cero: cierre cuadrado.

A2 (paso 3): faltante o sobrante: conserva el valor y observación; permite documentar el cierre.

E1 (paso 1): caja ya cerrada: muestra ese cierre sin modificarlo; una nueva jornada es otra caja.

E2 (paso 3): cantidades de denominaciones inválidas: solicita corregir.

**Postcondición:** Caja cerrada con movimientos delimitados. Las ventas posteriores pertenecen a otra jornada.

**Pendientes:** Q-06: quién ejecuta el cierre. Q-12: fondo de la nueva caja y retiros. El descuento salarial mencionado es práctica reportada, no función automática del sistema.

**Estado:** Base respaldada por entrevistas; redacción actualizada pendiente de revisión.

## CU-11 - Generar reportes

| Campo              | Detalle                                                                  |
|----------------------|----------------------------------------------------------------------------|
| Actor                | Administrador                                                              |
| Objetivo             | Consultar y exportar información operativa y entregar compras al contador. |
| Requisitos / proceso | RF-10, RF-17, RF-18, RF-22; RF-34 / PR-10                                  |
| Precondiciones       | Usuario autenticado con permiso del reporte.                               |
| Disparador           | Necesidad de revisar resultados, existencias o compras.                    |
| Evidencia            | E1, pp. 1-4; E2, pp. 2 y 4; E3, p. 4; E4, pp. 2-3 y 7-8                    |

### Flujo principal

| Paso   | Actor                                                | Sistema                                                            |
|----------|--------------------------------------------------------|----------------------------------------------------------------------|
| 1        | Elige tipo de reporte.                                 | Verifica acceso y presenta filtros.                                  |
| 2        | Selecciona fechas, jornada u otros filtros aplicables. | Consulta datos; conserva trazabilidad de anulaciones y devoluciones. |
| 3        | Revisa la vista previa.                                | Muestra información según el tipo solicitado.                        |
| 4        | Elige PDF o Excel y solicita descarga.                 | Genera el archivo con los mismos datos y filtros.                    |

### Alternativas y excepciones

A1 (paso 4): solo consulta en pantalla.

A2 (paso 1): productos: existencias, costo, precio público y utilidad; proveedores: nombre, teléfono y categoría.

A3 (paso 1): ventas por método, compras, movimientos, bajas, caja, clientes y stock bajo o agotado.

E1 (paso 1): permiso insuficiente: deniega.

E2 (paso 2): sin resultados: presenta reporte vacío identificado; fechas inválidas: solicita corrección.

**Postcondición:** Reporte consultado o exportado; operaciones fuente sin cambios. El contador recibe el reporte de compras sin iniciar sesión.

**Pendientes:** Q-06: reportes del vendedor. Q-15: definición de utilidad. Vencimientos son opcionales; no se supone que XML sea formato confirmado.

**Estado:** Base respaldada por entrevistas; redacción actualizada pendiente de revisión.

## CU-12 - Registrar inventario inicial y ajustes

| Campo              | Detalle                                                                 |
|----------------------|---------------------------------------------------------------------------|
| Actor                | Administrador                                                             |
| Objetivo             | Ingresar la toma física inicial y documentar correcciones de existencias. |
| Requisitos / proceso | RF-25, RF-26 / PR-12                                                      |
| Precondiciones       | Administrador autenticado; catálogo disponible y conteo físico.           |
| Disparador           | Arranque del sistema o diferencia detectada en un conteo.                 |
| Evidencia            | E2, p. 2; E3, p. 4                                                        |

### Flujo principal

| Paso   | Actor                                           | Sistema                                                    |
|----------|---------------------------------------------------|--------------------------------------------------------------|
| 1        | Selecciona inventario inicial o ajuste posterior. | Presenta productos y stock actual.                           |
| 2        | Ingresa cantidades físicas por unidad y motivo.   | Calcula diferencia; identifica entrada o salida requerida.   |
| 3        | Revisa el resumen y confirma.                     | Registra movimientos con responsable, fecha y justificación. |
| 4        | Consulta el resultado.                            | Actualiza stock y avisos de reposición.                      |

### Alternativas y excepciones

A1 (paso 1): baja identificada por pérdida o rotura: utiliza CU-06.

A2 (paso 2): sin diferencia: conserva el conteo sin crear movimiento de cantidad cero, como propuesta de diseño.

E1 (paso 2): cantidad negativa o motivo ausente: no registra.

E2: intento de cargar nuevamente la misma apertura: requiere revisión para evitar duplicación.

**Postcondición:** Existencias conciliadas mediante movimientos; no se inventa una compra ni una venta.

**Pendientes:** Q-18: autorización y reglas para ajustes positivos posteriores y corrección del inventario inicial.

**Estado:** Necesidad explícita; nuevo caso y controles propuestos pendientes de validación.

## CU-13 - Registrar devolución a proveedor

| Campo              | Detalle                                                                 |
|----------------------|---------------------------------------------------------------------------|
| Actor                | Administrador                                                             |
| Objetivo             | Documentar una devolución respaldada por nota de crédito del proveedor.   |
| Requisitos / proceso | RF-13 / PR-13                                                             |
| Precondiciones       | Compra identificada; unidades disponibles; nota de crédito como respaldo. |
| Disparador           | Se devuelve mercadería al proveedor.                                      |
| Evidencia            | E2, p. 2                                                                  |

### Flujo principal

| Paso   | Actor                                                                | Sistema                                                              |
|----------|------------------------------------------------------------------------|------------------------------------------------------------------------|
| 1        | Selecciona proveedor y compra original.                                | Muestra los productos recibidos.                                       |
| 2        | Ingresa productos, cantidades, motivo y referencia de nota de crédito. | Valida respaldo y cantidades respecto de la compra y stock disponible. |
| 3        | Revisa el efecto y confirma.                                           | Registra devolución y salida vinculadas a la compra y al documento.    |
| 4        | Consulta el registro.                                                  | Actualiza stock y conserva todos los antecedentes.                     |

### Alternativas y excepciones

A1 (paso 4): reembolso o reducción de deuda: debe registrarse según el tratamiento acordado; no implica efectivo inmediato por defecto.

E1 (paso 2): no hay nota de crédito o se exceden cantidades disponibles: no completa la devolución definitiva.

E2: devolución ya registrada para esas unidades: evita duplicar la salida.

**Postcondición:** Devolución respaldada y stock actualizado; documento de compra conservado.

**Pendientes:** Q-19: nota de crédito parcial, reemplazos, reembolsos, saldo a crédito y efecto sobre último costo.

**Estado:** Necesidad confirmada en E2; detalle del nuevo flujo pendiente de validación.

## CU-14 - Anular venta registrada

| Campo              | Detalle                                                                                |
|----------------------|------------------------------------------------------------------------------------------|
| Actor                | Administrador (propuesta de autorización)                                                |
| Objetivo             | Revertir una venta interna conservando su registro y efectos relacionados.               |
| Requisitos / proceso | RF-16 / PR-14                                                                            |
| Precondiciones       | Venta identificada; usuario autorizado; tratamiento fiscal aclarado antes de ejecutarlo. |
| Disparador           | Se detecta un error en una venta confirmada.                                             |
| Evidencia            | E2, p. 3; documento base, Q-08                                                           |

### Flujo principal

| Paso   | Actor                                            | Sistema                                                                           |
|----------|----------------------------------------------------|-------------------------------------------------------------------------------------|
| 1        | Busca la venta e indica motivo.                    | Muestra estado, productos, pagos y antecedentes.                                    |
| 2        | Revisa autorización y procedencia de la anulación. | Verifica que no esté anulada ni revertida por otra operación.                       |
| 3        | Confirma la reversión de la operación completa.    | Marca anulada, revierte efectos internos aplicables y restituye stock una sola vez. |
| 4        | Consulta el resultado.                             | Conserva auditoría y excluye la venta anulada de totales de ventas vigentes.        |

### Alternativas y excepciones

A1 (paso 2): devolución parcial o producto dañado: trata mediante CU-15, sin duplicar reposiciones.

A2: documento fiscal emitido: deriva al procedimiento externo acordado; la anulación interna no prueba autorización fiscal.

E1 (paso 2): sin autorización, fuera de plazo acordado o ya revertida: no procesa.

E2: falta definir devolución del dinero o efecto en caja cerrada: no presupone un ajuste automático.

**Postcondición:** Venta anulada visible en historial; efectos reversados sin duplicidad solo bajo la política aprobada.

**Pendientes:** Q-08: rol, plazo, dinero, caja cerrada y reversión parcial. Q-07: tratamiento fiscal. No se asume normativa vigente a partir de la transcripción.

**Estado:** Necesidad confirmada; flujo propuesto sujeto a definir autorizaciones y tratamiento fiscal.

## CU-15 - Registrar devolución de cliente

| Campo              | Detalle                                                            |
|----------------------|----------------------------------------------------------------------|
| Actor                | Administrador; Vendedor solo con autorización confirmada             |
| Objetivo             | Registrar productos devueltos, motivo y autorización administrativa. |
| Requisitos / proceso | RF-27 / PR-15                                                        |
| Precondiciones       | Venta identificable; autorización del administrador.                 |
| Disparador           | El cliente solicita devolución o cambio.                             |
| Evidencia            | E3, p. 2                                                             |

### Flujo principal

| Paso   | Actor                                         | Sistema                                                                                   |
|----------|-------------------------------------------------|---------------------------------------------------------------------------------------------|
| 1        | Selecciona venta, productos, cantidad y motivo. | Muestra unidades vendidas y devoluciones anteriores.                                        |
| 2        | Inspecciona estado del producto y autoriza.     | Valida cantidad pendiente de devolver y registra la decisión.                               |
| 3        | Define el destino de las unidades.              | Si son aptas, propone ingreso disponible; si están dañadas, exige tratamiento diferenciado. |
| 4        | Confirma con la resolución económica acordada.  | Registra devolución y movimientos vinculados, conservando venta y auditoría.                |

### Alternativas y excepciones

A1 (paso 3): mercancía dañada: propuesta de entrada no vendible o ingreso y baja vinculada; confirmar en Q-18.

A2 (paso 4): cambio por otro producto: vincular devolución y nueva venta, según política pendiente.

E1 (paso 2): sin autorización o cantidad superior a la pendiente: rechaza.

E2: unidades ya restituidas por anulación: evita una segunda entrada.

**Postcondición:** Devolución registrada; solo unidades aptas aumentan stock vendible bajo la política aprobada.

**Pendientes:** Q-18: plazo, condición, destino y reembolso/cambio. Q-07: documentos fiscales. No devolver automáticamente mercancía dañada a stock disponible.

**Estado:** Necesidad confirmada en E3; tratamiento de daños y dinero propuesto para validación.

# 7. Modelado de procesos de negocio

Se mantienen los identificadores de procesos del documento base, que no coinciden siempre con el número del caso de uso. Los nuevos procesos PR-12 a PR-15 cubren las cuatro ampliaciones. La administradora es responsable del proceso de negocio; cada ficha identifica al usuario que ejecuta la operación.

| Proceso   | Caso   | Resultado esperado                                                                                 |
|-------------|----------|------------------------------------------------------------------------------------------------------|
| PR-01       | CU-01    | Sesión activa; no se modifican existencias ni caja                                                   |
| PR-02       | CU-08    | Venta y pagos registrados en una jornada; stock descontado una sola vez                              |
| PR-03       | CU-05    | Compra y entradas vinculadas; último costo actualizado                                               |
| PR-04       | CU-07    | Contacto registrado o actualizado sin duplicar registros                                             |
| PR-05       | CU-10    | Caja cerrada con movimientos delimitados                                                             |
| PR-06       | CU-03    | Catálogo actualizado                                                                                 |
| PR-07       | CU-06    | Baja trazable en movimientos y reportes; no se registra como una venta                               |
| PR-08       | CU-09    | Caja actualizada; insumos de uso interno no incrementan stock vendible                               |
| PR-09       | CU-04    | Información consultada sin alterar inventario                                                        |
| PR-10       | CU-11    | Reporte consultado o exportado; operaciones fuente sin cambios                                       |
| PR-11       | CU-02    | Cuenta creada, modificada o inhabilitada con historial conservado                                    |
| PR-12       | CU-12    | Existencias conciliadas mediante movimientos; no se inventa una compra ni una venta                  |
| PR-13       | CU-13    | Devolución respaldada y stock actualizado; documento de compra conservado                            |
| PR-14       | CU-14    | Venta anulada visible en historial; efectos reversados sin duplicidad solo bajo la política aprobada |
| PR-15       | CU-15    | Devolución registrada; solo unidades aptas aumentan stock vendible bajo la política aprobada         |

## 7.1 Convención gráfica

Se usa BPMN simplificado: un pool E35, dos carriles (usuario autorizado y sistema), inicio de borde delgado, tareas redondeadas, compuerta exclusiva X, flechas de secuencia y fin de borde grueso. Los participantes externos entregan datos fuera de estos flujos; no se simulan integraciones.

Cada diagrama muestra el flujo principal y una salida por validación fallida. Corregir implica reintentar el caso; las variantes, cancelaciones y autorizaciones se detallan en la ficha. El inicio de sesión y la consulta de stock no requieren confirmación de escritura. En los demás procesos, confirmar precede a guardar.

## 7.2 Diagramas de procesos

### PR-01 - Iniciar sesión (CU-01)

![Diagrama de proceso PR-01: Iniciar sesión (CU-01)](figuras/pr01_proceso.png)

Evidencia: E2, pp. 4-5; E4, p. 4. Flujo actualizado según la ficha del caso de uso.

### PR-02 - Registrar venta (CU-08)

![Diagrama de proceso PR-02: Registrar venta (CU-08)](figuras/pr02_proceso.png)

Evidencia: E2, pp. 2-3; E3, pp. 1 y 3; E4, p. 4. Flujo actualizado según la ficha del caso de uso.

### PR-03 - Registrar compra (CU-05)

![Diagrama de proceso PR-03: Registrar compra (CU-05)](figuras/pr03_proceso.png)

Evidencia: E1, pp. 5-6; E2, p. 2; E3, pp. 4-5; E4, pp. 1-2 y 5. Flujo actualizado según la ficha del caso de uso.

### PR-04 - Gestionar contactos (CU-07)

![Diagrama de proceso PR-04: Gestionar contactos (CU-07)](figuras/pr04_proceso.png)

Evidencia: E3, pp. 4 y 6; E4, pp. 1, 3 y 5. Flujo actualizado según la ficha del caso de uso.

### PR-05 - Realizar cierre de caja (CU-10)

![Diagrama de proceso PR-05: Realizar cierre de caja (CU-10)](figuras/pr05_proceso.png)

Evidencia: E1, pp. 1-2; E3, pp. 1-3; E4, p. 5. Flujo actualizado según la ficha del caso de uso.

### PR-06 - Gestionar productos (CU-03)

![Diagrama de proceso PR-06: Gestionar productos (CU-03)](figuras/pr06_proceso.png)

Evidencia: E2, p. 1; E3, pp. 1 y 4-5; E4, pp. 1-2 y 5-6. Flujo actualizado según la ficha del caso de uso.

### PR-07 - Registrar baja de inventario (CU-06)

![Diagrama de proceso PR-07: Registrar baja de inventario (CU-06)](figuras/pr07_proceso.png)

Evidencia: E2, pp. 2 y 4; E3, pp. 2 y 4; E4, p. 6. Flujo actualizado según la ficha del caso de uso.

### PR-08 - Registrar gasto de caja (CU-09)

![Diagrama de proceso PR-08: Registrar gasto de caja (CU-09)](figuras/pr08_proceso.png)

Evidencia: E2, pp. 3-4; E3, p. 2; E4, p. 6. Flujo actualizado según la ficha del caso de uso.

### PR-09 - Consultar stock (CU-04)

![Diagrama de proceso PR-09: Consultar stock (CU-04)](figuras/pr09_proceso.png)

Evidencia: E1, pp. 1-4; E2, pp. 4-5; E4, pp. 2 y 6. Flujo actualizado según la ficha del caso de uso.

### PR-10 - Generar reportes (CU-11)

![Diagrama de proceso PR-10: Generar reportes (CU-11)](figuras/pr10_proceso.png)

Evidencia: E1, pp. 1-4; E2, pp. 2 y 4; E3, p. 4; E4, pp. 2-3 y 7-8. Flujo actualizado según la ficha del caso de uso.

### PR-11 - Gestionar usuarios y permisos (CU-02)

![Diagrama de proceso PR-11: Gestionar usuarios y permisos (CU-02)](figuras/pr11_proceso.png)

Evidencia: E2, p. 5; E4, pp. 7-8. Flujo actualizado según la ficha del caso de uso.

### PR-12 - Registrar inventario inicial y ajustes (CU-12)

![Diagrama de proceso PR-12: Registrar inventario inicial y ajustes (CU-12)](figuras/pr12_proceso.png)

Evidencia: E2, p. 2; E3, p. 4. Flujo nuevo propuesto para validación.

### PR-13 - Registrar devolución a proveedor (CU-13)

![Diagrama de proceso PR-13: Registrar devolución a proveedor (CU-13)](figuras/pr13_proceso.png)

Evidencia: E2, p. 2. Flujo nuevo propuesto para validación.

### PR-14 - Anular venta registrada (CU-14)

![Diagrama de proceso PR-14: Anular venta registrada (CU-14)](figuras/pr14_proceso.png)

Evidencia: E2, p. 3; documento base, Q-08. Flujo nuevo propuesto para validación.

### PR-15 - Registrar devolución de cliente (CU-15)

![Diagrama de proceso PR-15: Registrar devolución de cliente (CU-15)](figuras/pr15_proceso.png)

Evidencia: E3, p. 2. Flujo nuevo propuesto para validación.

# 8. Matriz de trazabilidad

La matriz conserva los códigos del documento base. Las agrupaciones evitan atribuir textos exactos al documento de requisitos v0.1, no adjunto. La cobertura indica dónde se modela cada necesidad; no equivale a aprobación de todos sus detalles.

| RF          | Necesidad                                   | CU          | PR          | Fuente             |
|---------------|-----------------------------------------------|---------------|---------------|----------------------|
| RF-01         | Consultar inventario                          | CU-04         | PR-09         | E2 p. 1              |
| RF-02, 03, 04 | Datos y gestión del producto (grupo heredado) | CU-03         | PR-06         | E2 p. 1              |
| RF-05         | Eliminar permanentemente: rechazado           | No aplica     | No aplica     | E2 p. 1              |
| RF-06         | Categorías obligatorias                       | CU-03         | PR-06         | E2 p. 1              |
| RF-07         | Precio de venta; fórmula pendiente            | CU-03, 08     | PR-06, 02     | E3 p. 1; E4 p. 6     |
| RF-08         | Configurar stock mínimo                       | CU-03         | PR-06         | E2 pp. 1-2           |
| RF-09         | Avisos de reposición                          | CU-04, 06, 12 | PR-09, 07, 12 | E2 p. 5; E4 p. 6     |
| RF-10, 17     | Consultar/exportar reportes                   | CU-11         | PR-10         | E2 p. 2; E4 p. 7     |
| RF-11         | Registrar compras                             | CU-05         | PR-03         | E2 p. 2; E4 p. 5     |
| RF-12         | Bajas por pérdida o deterioro                 | CU-06         | PR-07         | E2 p. 2              |
| RF-13         | Devolver a proveedor con nota de crédito      | CU-13         | PR-13         | E2 p. 2              |
| RF-14, 23     | Usuarios, roles y permisos                    | CU-02         | PR-11         | E4 pp. 7-8           |
| RF-15         | Registrar venta                               | CU-08         | PR-02         | E2 p. 2; E4 p. 4     |
| RF-16         | Anular sin borrar historial                   | CU-14         | PR-14         | E2 p. 3              |
| RF-18         | Ventas por forma de pago                      | CU-08, 10, 11 | PR-02, 05, 10 | E2 p. 3; E3 p. 3     |
| RF-19         | Registrar gastos de caja                      | CU-09         | PR-08         | E2 pp. 3-4           |
| RF-20         | Cerrar caja y generar reporte                 | CU-10         | PR-05         | E3 pp. 1-3           |
| RF-21         | Autenticar usuario                            | CU-01         | PR-01         | E2 p. 4; E4 p. 4     |
| RF-22         | Desglose de bajas                             | CU-06, 11     | PR-07, 10     | E2 p. 4              |
| RF-24         | Gestionar clientes/proveedores                | CU-07         | PR-04         | E3 pp. 4, 6; E4 p. 5 |

## 8.1 Requisitos nuevos propuestos

| ID   | Requisito a incorporar                                             | Caso    | Fuente      |
|--------|----------------------------------------------------------------------|-----------|---------------|
| RF-25  | Registrar toma física inicial por unidades.                          | CU-12     | E2 p. 2       |
| RF-26  | Registrar ajustes con motivo y movimiento.                           | CU-12     | E3 p. 4       |
| RF-27  | Registrar devolución del cliente con autorización.                   | CU-15     | E3 p. 2       |
| RF-28  | Dividir pagos entre efectivo, transferencia y tarjeta.               | CU-08     | E3 p. 3       |
| RF-29  | Calcular vuelto con efectivo entregado y aplicado.                   | CU-08     | E3 p. 3       |
| RF-30  | Gestionar caja por jornada, fondo y apertura automática tras cierre. | CU-08, 10 | E3 pp. 1-3    |
| RF-31  | Contar denominaciones y registrar diferencia de caja.                | CU-10     | E3 p. 1       |
| RF-32  | Usar último costo de compra, sin promedio ponderado.                 | CU-03, 05 | E3 pp. 4-5    |
| RF-33  | Registrar condición de compra: contado o crédito.                    | CU-05     | E4 pp. 1, 5   |
| RF-34  | Ampliar reportes de productos, contactos, compras y caja.            | CU-11     | E4 pp. 2-3, 8 |
| RF-35  | Identificar por código interno, nombre y, opcionalmente, barras.     | CU-04     | E4 p. 2       |
| RF-36  | Restringir cambios excepcionales de precio al administrador.         | CU-03, 08 | E3 p. 1       |

Los códigos son propuestos dentro de esta actualización y deben conciliarse con cualquier versión más reciente del catálogo de requisitos. La gestión de vencimientos y sus alertas se mantiene como mejora opcional solicitada en E4, p. 2; no se fuerza su inclusión en el alcance obligatorio.

## 8.2 Restricciones transversales

Se conservan las restricciones RNF del documento base que apliquen: acceso por rol, disponibilidad solicitada 24/7, uso desde teléfono y portátil, validación de entradas, confirmación de registros y consistencia de movimientos. No se inventan tiempos de respuesta, porcentajes de disponibilidad, número máximo de usuarios ni reglas de bloqueo no acordadas. Su numeración y valores deben cotejarse con el documento de requisitos vigente.

## 8.3 Reglas de negocio consolidadas

| Regla       | Contenido                                                                                                                            | Fuente            |
|---------------|----------------------------------------------------------------------------------------------------------------------------------------|---------------------|
| RN-01         | No eliminar permanentemente productos, aun sin movimientos; conservar historial.                                                       | E2 p. 1             |
| RN-02 y RN-03 | Las restricciones fiscales heredadas sobre anulación y notas de crédito quedan por aclarar. No se usan como regla tributaria validada. | E2 p. 3; Q-07       |
| RN-04         | Separar gastos de insumos, pagos de compras y movimientos de stock; no duplicar efectos.                                               | E2 pp. 3-4; E4 p. 6 |
| RN-05         | Administrador y vendedor; permisos adicionales del vendedor pendientes de conciliación.                                                | E2 p. 5; E4 p. 8    |
| RN-06         | Producto con identificador único y categoría obligatoria.                                                                              | Base CU-03; E2 p. 1 |
| RN-07         | Toda baja requiere cantidad válida y justificación.                                                                                    | Base CU-06; E4 p. 6 |
| RN-08 (nueva) | Inventario y ventas en unidades; un precio público por producto, sin tarifa mayorista.                                                 | E4 p. 2             |
| RN-09 (nueva) | Último costo de compra; no promedio ponderado.                                                                                         | E3 pp. 4-5          |
| RN-10 (nueva) | El vendedor no modifica precios ni aplica descuentos.                                                                                  | E3 p. 1             |
| RN-11 (nueva) | Caja por jornada entre apertura y cierre, no por fecha calendario.                                                                     | E3 pp. 1-3          |
| RN-12 (nueva) | Una devolución no debe restituir dos veces la misma unidad. Tratamiento de dañados pendiente.                                          | Propuesta; Q-18     |
| RN-13 (nueva) | No limitar un producto a un proveedor exclusivo.                                                                                       | E4 p. 1             |

## 8.4 Cálculos de caja y ejemplo

Efectivo esperado = fondo inicial + cobros netos en efectivo + otros ingresos en efectivo registrados - egresos en efectivo. Cobros netos excluye el vuelto entregado. Transferencias, tarjetas y ventas a crédito se muestran por separado; no se suman al efectivo físico.

Diferencia = efectivo contado - efectivo esperado. Un valor positivo es sobrante y uno negativo es faltante. Ejemplo: fondo \$20 + cobros netos \$100 - gastos \$15 = \$105 esperados. Si se cuentan \$103, hay un faltante de \$2. Una transferencia adicional de \$30 no cambia los \$105 esperados en efectivo.

Ejemplo de pago combinado: venta de \$18; transferencia de \$8 y efectivo aplicado de \$10. Si el cliente entrega un billete de \$20, el vuelto es \$10 y el incremento neto de caja es \$10.

# 9. Preguntas y ambigüedades pendientes

| ID         | Decisión o pregunta                                                                                                                                                           | Estado                           |
|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Q-01 a Q-05  | No se dispone del texto completo de las preguntas heredadas. Recuperar del documento de requisitos; no darlas por resueltas por inferencia.                                     | Sin texto fuente                   |
| Q-06         | Precisar si el vendedor crea/edita clientes, registra gastos, cierra caja o consulta reportes. E4 aprueba procesos amplios pero vuelve a describir permisos limitados al final. | Parcial / contradictorio           |
| Q-07         | Definir si se integra SRI o se registra internamente para facturar fuera. Acordar documentos y tratamiento de notas de crédito y anulación fiscal.                              | Pendiente; proceso actual conocido |
| Q-08         | Definir quién anula, plazo, reintegro de dinero, caja cerrada y relación con devoluciones.                                                                                      | Pendiente                          |
| Q-09         | Efectivo, transferencia, tarjeta y pagos combinados confirmados. El crédito comercial pasa a Q-14.                                                                              | Resuelta en estos métodos          |
| Q-10         | Confirmar cuándo se usa consumidor final y qué datos del cliente son obligatorios.                                                                                              | Parcial                            |
| Q-11         | Definir intentos fallidos, recuperación y bloqueo; no hay aprobación de tres intentos.                                                                                          | Pendiente                          |
| Q-12         | Fondo fijo o cero y apertura automática confirmados; falta definir monto, reposición, retiro y arrastre a la siguiente caja.                                                    | Parcial                            |
| Q-13 (nueva) | Rol contador: E4 acuerda no implementarlo; recibirá reporte de compras.                                                                                                         | Resuelta                           |
| Q-14 (nueva) | Precisar crédito de ventas y compras: autorización, vencimientos, abonos, saldos y reportes.                                                                                    | Pendiente                          |
| Q-15 (nueva) | Definir cálculo de precio y utilidad, impuestos y cambio de precio público con último costo.                                                                                    | Pendiente                          |

| ID   | Decisión o pregunta                                                                                                                | Estado             |
|--------|--------------------------------------------------------------------------------------------------------------------------------------|----------------------|
| Q-16   | Confirmar lector de barras, canal de alertas y eventual control por vencimientos; las mejoras opcionales no son compromisos.         | Opcional / pendiente |
| Q-17   | Precisar consumo interno y relación gasto-compra-inventario. E2 excluye insumos y E4 acepta una rama genérica que afecta inventario. | Pendiente            |
| Q-18   | Definir ajustes posteriores, devoluciones de cliente, destino de dañados y reembolso/cambio.                                         | Pendiente            |
| Q-19   | Definir efectos económicos de devolución a proveedor, devoluciones parciales y efecto sobre último costo.                            | Pendiente            |
| Q-20   | Confirmar límite real de cuentas. Una administradora y tres vendedores son usuarios previstos.                                       | Pendiente            |

# 10. Cambios respecto de la versión 0.2

| Elemento       | Actualización                                                                                                 |
|------------------|-----------------------------------------------------------------------------------------------------------------|
| Casos y procesos | De 11 a 15. Se conserva la numeración anterior y se agregan CU/PR-12 a 15.                                      |
| Actores          | Dos actores directos. Contador sin acceso; cliente/proveedor son participantes; SRI sin integración confirmada. |
| Productos        | Categoría obligatoria, unidades, último costo, precio público y cambios solo por administrador.                 |
| Compras          | Fecha y número de factura, proveedor, cantidades, valores y contado/crédito.                                    |
| Ventas           | Pagos combinados, cálculo de vuelto y distinción entre cancelar borrador, anular y devolver.                    |
| Caja             | Jornada que cruza medianoche, fondo, apertura automática, denominaciones y separación de métodos.               |
| Gastos           | Se evita que un gasto de insumos ingrese al inventario o duplique un pago de compra.                            |
| Reportes         | Productos, contactos, compras para contador, caja, movimientos, bajas y ventas por método.                      |
| Validación       | Se sustituyen estados genéricos por evidencia concreta y pendientes; no se certifica aprobación total.          |

# 11. Herramientas y mantenimiento

Word permite editar las especificaciones y tablas. El PDF sirve para revisión y entrega. Los diagramas se han incorporado como imágenes; para cambios de estructura pueden reconstruirse en diagrams.net, Bizagi o Visual Paradigm usando los identificadores y flujos de este documento.

# 12. Observaciones del equipo

- Presentar a la representante los cuatro casos nuevos y las decisiones Q-06, Q-07, Q-08, Q-12 y Q-18 antes de cerrar el alcance.

- Sincronizar RF-25 a RF-36 y las reglas nuevas con la versión vigente de requisitos; mantener RF-05 como rechazado y RF-13 ahora cubierto por CU-13.

- Corregir los diagramas y requisitos previos que trataban todos los cobros como efectivo o la jornada como un día calendario.

- No convertir afirmaciones de la transcripción sobre normativa o descuentos salariales en automatizaciones ni requisitos jurídicos.

- Validar la fórmula de utilidad y los permisos, sin alterar datos históricos al cambiar el precio actual de un producto.

# 13. Resumen de la versión 0.3

| Elemento                         | Resultado                                                                                               |
|------------------------------------|-----------------------------------------------------------------------------------------------------------|
| Actores directos                   | 2: Administrador y Vendedor                                                                               |
| Participantes externos conservados | Cliente, Proveedor y SRI como contexto; contador recibe reportes                                          |
| Casos de uso especificados         | 15                                                                                                        |
| Procesos modelados                 | 15                                                                                                        |
| Diagramas UML                      | 3 paneles con los 15 casos de uso                                                                         |
| Diagramas BPMN simplificados       | 15                                                                                                        |
| Nuevos requisitos propuestos       | 12: RF-25 a RF-36                                                                                         |
| Requisito rechazado                | RF-05: eliminación permanente                                                                             |
| Cobertura recuperada               | RF-13: devolución a proveedor                                                                             |
| Estado general                     | Consolidación basada en entrevistas; pendiente de validación final de flujos nuevos y preguntas señaladas |

La aceptación verbal de procesos en la entrevista 4 se utiliza como evidencia de las necesidades descritas. No sustituye la aprobación explícita de los detalles añadidos en esta versión.
