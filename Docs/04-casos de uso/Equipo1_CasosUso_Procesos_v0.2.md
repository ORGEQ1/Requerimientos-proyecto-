# DOCUMENTO DE CASOS DE USO Y MODELADO DE PROCESOS v0.2

**Pontificia Universidad Católica del Ecuador – Sede Ambato**
Carrera de Sistemas de Información

| Campo | Detalle |
|---|---|
| **Asignatura** | Ingeniería de Requerimientos |
| **Proyecto** | Inventario E35 – Licorería E35 (Riobamba, Ecuador) |
| **Equipo** | Equipo N° 1 |
| **Integrantes** | Gabriel Guambo – SCRUM Master<br>Naomi Vallejo – Tester / Product Owner<br>Katherine Santamaria – Backend<br>Paula Camacho – Frontend<br>Misael Quishpe – Full Stack<br>Doménica Viscarra – Diseñadora UX/UI<br>Alex Mora – Stakeholder |
| **Stakeholder principal** | Caterine Parreño / Administradora del negocio |
| **Documento base** | Documento de Requisitos v0.1 |
| **Versión** | 0.2 |
| **Fecha** | 18/11/2026 |
| **Estado** | Borrador — Pendiente de validación |

---

## 1. Control de versiones

| Versión | Fecha | Responsable | Descripción |
|---|---|---|---|
| 0.1 | 16/10/2026 | Equipo | Primera versión de requisitos obtenidos mediante el proceso de elicitación |
| 0.2 | 18/11/2026 | Equipo | Registro de actores, casos de uso, especificaciones y diagramas de actividad de los procesos |

---

## 2. Relación con el Documento de Requisitos v0.1

### 2.1 Propósito

Este documento da continuidad al Documento de Requisitos v0.1. Su finalidad es transformar los requisitos identificados en una descripción del **comportamiento esperado del sistema** (casos de uso) y de la **forma en que se realiza el trabajo** en la organización (procesos de negocio).

### 2.2 Insumos que se toman del documento v0.1

- stakeholders (ST-xx), que darán origen a los actores;
- requisitos funcionales (RF-xx), que se agruparán en casos de uso;
- requisitos no funcionales (RNF-xx), que se vinculan como restricciones de los casos de uso;
- reglas de negocio (RN-xx), que se aplican dentro de los flujos y de los procesos;
- preguntas y ambigüedades pendientes (Q-xx).

### 2.3 Lo que agrega esta versión

- identificación y descripción de actores;
- catálogo y diagrama de casos de uso (UML);
- especificación detallada de cada caso de uso;
- diagramas de actividad de los procesos de negocio, en notación BPMN 2.0;
- trazabilidad Requisito → Caso de uso → Proceso.

> **Importante:** todo caso de uso debe estar respaldado por al menos un requisito funcional del documento v0.1. Si durante el modelado aparece una funcionalidad nueva, primero se registra como requisito y luego se modela.

---

## 3. Actores del sistema

### 3.1 Convención

Los actores se identifican como AC-01, AC-02, AC-03, etc. Un actor es un **rol** que interactúa con el sistema (no una persona concreta). Puede ser una persona, otro sistema o un dispositivo externo.

| Tipo de actor | Significado |
|---|---|
| **Primario** | Inicia el caso de uso para lograr un objetivo propio |
| **Secundario** | Participa o presta un servicio dentro del caso de uso, pero no lo inicia |
| **Externo (sistema)** | Otro sistema o servicio con el que se intercambia información (correo, pasarela de pago, API) |

### 3.2 Matriz de actores

| ID | Actor | Tipo | Descripción / responsabilidades | Stakeholder |
|---|---|---|---|---|
| AC-01 | Administrador | Primario | Gestiona productos, compras, bajas, usuarios, gastos, cierre de caja y reportes. | ST-01 |
| AC-02 | Vendedor | Primario | Registra ventas, consulta el stock y gestiona clientes. Hasta 3 cuentas (RNF-14). | ST-02 |
| AC-03 | Proveedor | Secundario | Entrega la mercadería con su factura; sus datos se registran en Contactos. | — |
| AC-04 | Cliente | Secundario | Pide productos, paga y recibe la factura. | — |
| AC-05 | SRI | Externo (sistema) | Autoriza las facturas electrónicas. Integración por definir (Q-07). | — |

---

## 4. Catálogo de casos de uso

### 4.1 Convención de identificación y nombrado

Los casos de uso se identifican como CU-01, CU-02, CU-03, etc. El nombre se redacta con **verbo en infinitivo + objeto** desde el punto de vista del actor (por ejemplo: «Registrar pedido», «Consultar historial»). Se evita nombrar pantallas, botones o tecnologías.

### 4.2 Matriz de casos de uso

| ID | Caso de uso | Actor principal | RF relacionados | Prioridad | Estado |
|---|---|---|---|---|---|
| CU-01 | Iniciar sesión | AC-02 | RF-21 | Alta | Pendiente |
| CU-02 | Gestionar usuarios y permisos | AC-01 | RF-23, RF-14 | Alta | Pendiente |
| CU-03 | Gestionar productos | AC-01 | RF-02, RF-03, RF-04, RF-06, RF-07, RF-08 | Alta | Pendiente |
| CU-04 | Consultar stock | AC-02 | RF-01, RF-09 | Alta | Pendiente |
| CU-05 | Registrar compra | AC-01 | RF-11 | Alta | Pendiente |
| CU-06 | Registrar baja de inventario | AC-01 | RF-12, RF-22 | Media | Pendiente |
| CU-07 | Gestionar contactos | AC-02 | RF-24 (nuevo) | Media | Pendiente |
| CU-08 | Registrar venta | AC-02 | RF-15, RF-16, RF-18 | Alta | Pendiente |
| CU-09 | Registrar gasto de caja | AC-01 | RF-19 | Media | Pendiente |
| CU-10 | Realizar cierre de caja | AC-01 | RF-20, RF-18 | Alta | Pendiente |
| CU-11 | Generar reportes | AC-01 | RF-10, RF-17, RF-18, RF-22 | Media | Pendiente |

*Prioridad sugerida: Alta (imprescindible para la primera entrega), Media (importante, puede esperar una iteración) y Baja (deseable).*

---

## 5. Diagrama de casos de uso

### 5.1 Elementos de la notación UML

| Elemento | Representación | Uso |
|---|---|---|
| **Actor** | Figura humana con nombre | Rol externo que interactúa con el sistema |
| **Caso de uso** | Elipse con nombre | Funcionalidad que entrega un resultado de valor al actor |
| **Límite del sistema** | Rectángulo con el nombre del sistema | Separa lo que está dentro del alcance de lo que está fuera |
| **Asociación** | Línea continua | Relaciona un actor con el caso de uso en el que participa |
| **«include»** | Flecha discontinua del caso base al incluido | Comportamiento obligatorio que el caso base siempre ejecuta |
| **«extend»** | Flecha discontinua del caso extensor al caso base | Comportamiento opcional que se ejecuta solo bajo una condición |
| **Generalización** | Línea continua con punta triangular hueca | Un actor o caso de uso es una especialización de otro |

### 5.2 Ejemplo de referencia

> *Figura 1. Ejemplo de diagrama de casos de uso (solo como guía de notación).*
> Sistema de Gestión de Citas (ejemplo): el actor **Paciente** se asocia con CU-01 Registrar cuenta, CU-02 Agendar cita (que «include» CU-06 Iniciar sesión) y CU-03 Cancelar cita (extendido por CU-04 Enviar notificación, «extend»). El actor **Recepcionista** se asocia con CU-05 Gestionar agenda. El actor externo **Sistema de correo** se asocia con CU-04 Enviar notificación.

### 5.3 Diagrama de casos de uso del proyecto

El diagrama se presenta dividido por módulo. *(Las figuras originales son imágenes en el PDF; aquí se describen sus elementos y conclusiones.)*

#### Figura 2a. Módulo de Administración

- **Actores:** Usuario; Administrador (hereda del Usuario).
- **Casos de uso:** Iniciar sesión («include» Validar permisos); Crear usuario («include» Asignar rol y permisos); Editar / deshabilitar usuario; Gestionar permisos («include» Asignar rol y permisos).
- **Conclusiones:**
  1. El sistema admite n usuarios; cada uno inicia sesión y el sistema valida siempre sus permisos antes de dejar usar un módulo.
  2. Solo el Administrador crea, edita o deshabilita usuarios.
  3. Al crear un usuario siempre se le asigna un rol y sus permisos, por lo que nadie entra al sistema sin un nivel de acceso definido.
  4. Los permisos controlan qué puede hacer cada usuario en Ventas, Inventario, Caja y Reportes.

#### Figura 2b. Módulo de Ventas

- **Actores:** Vendedor; Administrador (hereda del Vendedor).
- **Casos de uso:** Generar factura de venta («include» Seleccionar cliente y Descontar stock); Gestionar contactos (cliente / proveedor), extendido por Crear contacto, Consultar contacto, Actualizar contacto y Deshabilitar contacto («extend»).
- **Conclusiones:**
  1. Para emitir una factura de venta siempre se necesita un cliente registrado («include»); por eso Ventas depende de Contactos.
  2. Cada factura descuenta automáticamente el stock, lo que conecta Ventas con el módulo de Inventario.
  3. Los contactos (clientes y proveedores) se gestionan con un CRUD: crear, consultar, actualizar y deshabilitar.
  4. Los contactos se deshabilitan en lugar de borrarse, para no perder el historial de facturas y compras asociadas.

#### Figura 2c. Módulo de Inventario

- **Actores:** Vendedor; Administrador (hereda del Vendedor).
- **Casos de uso:** Consultar stock; Gestionar productos (CRUD) («include» Definir código, precio, margen, categoría, IVA y stock mínimo); Registrar compra («include» Seleccionar proveedor y Registrar movimiento de inventario); Ajustar inventario (dañado / roto / otro) («include» Registrar movimiento de inventario).
- **Conclusiones:**
  1. El Vendedor solo consulta el stock y compara la cantidad total con el stock mínimo, sin modificar el inventario.
  2. El Administrador gestiona los productos con sus datos clave: código, descripción, precio, margen de ganancia, categoría, IVA y stock mínimo.
  3. Toda compra se asocia a un proveedor y genera un movimiento de inventario que aumenta el stock.
  4. Los ajustes por producto dañado, roto u otro motivo también quedan como movimientos, así se puede rastrear cada cambio del stock.

#### Figura 2d. Módulo de Caja

- **Actores:** Vendedor; Administrador (hereda del Vendedor).
- **Casos de uso:** Registrar gasto de caja; Cierre de caja («include» Calcular saldo (ventas − gastos)).
- **Conclusiones:**
  1. Cualquier usuario puede registrar los gastos que salen de la caja durante el día.
  2. Si el gasto afecta al inventario (por ejemplo, una compra urgente de producto), se registra además un movimiento de inventario («extend»).
  3. El Administrador realiza el cierre de caja, que siempre calcula el saldo a partir de las ventas y los gastos («include»).
  4. Así la caja queda conectada con Ventas e Inventario y el dinero coincide con lo vendido y lo gastado.

#### Módulo de Reportes

- **Actores:** Vendedor; Administrador (hereda del Vendedor).
- **Casos de uso:** Reporte de ventas, Reporte de inventario y Reporte de compras (todos «include» Filtrar por fechas); Exportar reporte (PDF / Excel), que extiende («extend») a los tres reportes.

### 5.4 Lista de verificación del diagrama

| Criterio | Cumple (Sí / No) |
|---|---|
| Todos los actores de la sección 3 aparecen en el diagrama | **No** – Proveedor, Cliente y SRI no están dibujados; deben agregarse como actores secundarios. |
| Todos los casos de uso de la sección 4 aparecen dentro del límite del sistema | Sí (el diagrama se presenta dividido por módulo). |
| Cada caso de uso está asociado al menos a un actor (directamente o mediante include/extend) | Sí |
| Los nombres usan verbo en infinitivo + objeto | **No** – «Reporte de ventas / inventario / compras» y «Cierre de caja» deben renombrarse a «Generar reporte…» y «Realizar cierre de caja». |
| Las relaciones «include» y «extend» tienen la dirección correcta | Sí |
| El diagrama no describe secuencias de pasos ni pantallas | Sí |

---

## 6. Especificación de casos de uso

### 6.1 Instrucciones

Cada caso de uso del catálogo se describe con la plantilla siguiente. Los flujos se redactan como un diálogo actor–sistema, en frases cortas y en presente.

- **Flujo principal:** camino en el que todo sale bien (escenario de éxito).
- **Flujos alternativos:** variantes válidas que también terminan con éxito (se numeran 3a, 3b… según el paso donde se originan).
- **Flujos de excepción:** situaciones de error o cancelación y cómo responde el sistema (E1, E2…).

---

### 6.2 Especificación CU-01: Iniciar sesión

| Campo | Detalle |
|---|---|
| **ID** | CU-01 |
| **Nombre** | Iniciar sesión |
| **Actor principal** | AC-02 Vendedor (también AC-01 Administrador) |
| **Actores secundarios** | Ninguno |
| **Descripción** | Permite que un usuario registrado ingrese al sistema con sus credenciales y vea solo los módulos de su rol. |
| **Requisitos relacionados** | RF-21, RNF-11, RNF-13, RNF-14 |
| **Reglas de negocio** | RN-05 |
| **Precondiciones** | El usuario tiene una cuenta activa creada por el Administrador. |
| **Disparador** | El usuario abre la página web del sistema. |

**Flujo principal**

| Paso | Actor | Sistema |
|---|---|---|
| 1 | Abre la página del sistema. | Muestra el formulario de inicio de sesión. |
| 2 | Ingresa nombre de usuario y contraseña. | Verifica las credenciales con la contraseña cifrada. |
| 3 | | Verifica que la cuenta esté activa. |
| 4 | | Carga el rol y los permisos del usuario. |
| 5 | | Muestra la pantalla de inicio con el resumen (gráficas, avisos y accesos) y solo los módulos permitidos. |

**Flujos alternativos**

| ID | Paso de origen | Condición | Acciones |
|---|---|---|---|
| A1 | 4 | El usuario es Vendedor | El sistema muestra solo Ventas, Consulta de stock y las opciones permitidas (RN-05). |

**Flujos de excepción**

| ID | Paso de origen | Situación de error | Respuesta del sistema |
|---|---|---|---|
| E1 | 2 | Usuario o contraseña incorrectos | Muestra «Credenciales incorrectas» y vuelve al paso 2. |
| E2 | 3 | Cuenta deshabilitada | Niega el acceso y pide contactar al Administrador. |

| Campo | Detalle |
|---|---|
| **Postcondiciones** | El usuario tiene una sesión activa con los permisos de su rol. |
| **Frecuencia de uso** | 4 a 8 veces al día (4 cuentas) |
| **Prioridad** | Alta |
| **Preguntas pendientes** | Q-11 |
| **Estado** | Pendiente de validación |

---

### 6.3 Especificación CU-02: Gestionar usuarios y permisos

| Campo | Detalle |
|---|---|
| **ID** | CU-02 |
| **Nombre** | Gestionar usuarios y permisos |
| **Actor principal** | AC-01 Administrador |
| **Actores secundarios** | Ninguno |
| **Descripción** | Permite crear, editar y deshabilitar cuentas de usuario y asignarles un rol con sus permisos. |
| **Requisitos relacionados** | RF-23, RF-14, RNF-13, RNF-14 |
| **Reglas de negocio** | RN-05 |
| **Precondiciones** | El Administrador inició sesión (CU-01). |
| **Disparador** | El Administrador necesita dar de alta o cambiar el acceso de un empleado. |

**Flujo principal**

| Paso | Actor | Sistema |
|---|---|---|
| 1 | Entra al módulo de Administración. | Muestra la lista de usuarios. |
| 2 | Elige «Nuevo usuario» e ingresa nombre, usuario y contraseña. | Valida que el nombre de usuario no exista. |
| 3 | Asigna el rol (Administrador o Vendedor). | Asigna los permisos del rol. |
| 4 | Confirma. | Guarda el usuario como activo con la contraseña cifrada. |
| 5 | | Muestra la confirmación del registro. |

**Flujos alternativos**

| ID | Paso de origen | Condición | Acciones |
|---|---|---|---|
| A1 | 2 | Se elige editar un usuario existente | Se modifican datos o rol y el sistema guarda los cambios. |
| A2 | 2 | Se elige deshabilitar un usuario | El sistema lo marca como inactivo sin borrar su historial. |

**Flujos de excepción**

| ID | Paso de origen | Situación de error | Respuesta del sistema |
|---|---|---|---|
| E1 | 2 | El nombre de usuario ya existe | Muestra «Usuario duplicado» y pide otro nombre. |
| E2 | 4 | Se supera el número de cuentas previsto (1 Administrador y 3 Vendedores) | Avisa al Administrador y no crea la cuenta. |

| Campo | Detalle |
|---|---|
| **Postcondiciones** | La cuenta queda creada o actualizada con su rol y permisos. |
| **Frecuencia de uso** | Ocasional (pocas veces al año) |
| **Prioridad** | Alta |
| **Preguntas pendientes** | — |
| **Estado** | Pendiente de validación |

---

### 6.4 Especificación CU-03: Gestionar productos

| Campo | Detalle |
|---|---|
| **ID** | CU-03 |
| **Nombre** | Gestionar productos |
| **Actor principal** | AC-01 Administrador |
| **Actores secundarios** | Ninguno |
| **Descripción** | Permite registrar, modificar y desactivar productos del catálogo con sus datos de venta y su stock mínimo. |
| **Requisitos relacionados** | RF-02, RF-03, RF-04, RF-06, RF-07, RF-08, RF-14, RNF-03, RNF-04, RNF-06, RNF-12 |
| **Reglas de negocio** | RN-01, RN-06 |
| **Precondiciones** | El Administrador inició sesión. |
| **Disparador** | Llega un producto nuevo o cambia el precio de un producto. |

**Flujo principal**

| Paso | Actor | Sistema |
|---|---|---|
| 1 | Entra a Productos y elige «Nuevo producto». | Muestra el formulario del producto. |
| 2 | Ingresa código, descripción, precio, margen, IVA y stock mínimo; elige una categoría (opcional). | Valida que los datos estén completos y que el código no exista. |
| 3 | | Calcula el precio de venta (costo + margen + IVA). |
| 4 | Revisa y confirma. | Guarda el producto como activo. |
| 5 | | Muestra la confirmación; el producto queda disponible para la venta. |

**Flujos alternativos**

| ID | Paso de origen | Condición | Acciones |
|---|---|---|---|
| A1 | 1 | Editar un producto existente | Busca el producto, cambia sus datos y el sistema guarda los cambios. |
| A2 | 1 | Desactivar un producto con historial | El sistema lo marca como inactivo y deja de mostrarlo en ventas (RN-01). |
| A3 | 2 | La categoría no existe | El Administrador crea la categoría y continúa (RF-06). |

**Flujos de excepción**

| ID | Paso de origen | Situación de error | Respuesta del sistema |
|---|---|---|---|
| E1 | 2 | Datos incompletos, código duplicado o valores inválidos | Muestra el error y no guarda (RNF-12). |
| E2 | A2 | Se intenta eliminar el producto | No lo permite; solo ofrece desactivarlo (RN-01). |

| Campo | Detalle |
|---|---|
| **Postcondiciones** | El producto queda registrado o actualizado en el catálogo. |
| **Frecuencia de uso** | Varias veces por semana |
| **Prioridad** | Alta |
| **Preguntas pendientes** | — |
| **Estado** | Pendiente de validación |

---

### 6.5 Especificación CU-04: Consultar stock

| Campo | Detalle |
|---|---|
| **ID** | CU-04 |
| **Nombre** | Consultar stock |
| **Actor principal** | AC-02 Vendedor (también AC-01 Administrador) |
| **Actores secundarios** | Ninguno |
| **Descripción** | Permite ver la cantidad disponible de un producto y compararla con su stock mínimo. |
| **Requisitos relacionados** | RF-01, RF-09, RNF-02, RNF-03, RNF-09 |
| **Reglas de negocio** | RN-05 |
| **Precondiciones** | El usuario inició sesión. |
| **Disparador** | Un cliente pregunta por un producto o el usuario revisa el inventario. |

**Flujo principal**

| Paso | Actor | Sistema |
|---|---|---|
| 1 | Entra al módulo de Inventario. | Muestra la lista de productos. |
| 2 | Escribe el nombre, código o categoría. | Busca sin distinguir mayúsculas ni tildes y con coincidencia parcial. |
| 3 | Selecciona el producto. | Muestra stock actual, stock mínimo y precio. |
| 4 | | Resalta el producto si su stock es igual o menor al mínimo. |

**Flujos alternativos**

| ID | Paso de origen | Condición | Acciones |
|---|---|---|---|
| A1 | 4 | Stock igual o menor al mínimo | Muestra la alerta de stock bajo; el Vendedor avisa al Administrador. |

**Flujos de excepción**

| ID | Paso de origen | Situación de error | Respuesta del sistema |
|---|---|---|---|
| E1 | 2 | No hay coincidencias | Muestra «Producto no encontrado». |

| Campo | Detalle |
|---|---|
| **Postcondiciones** | El usuario conoce la disponibilidad del producto; el inventario no cambia. |
| **Frecuencia de uso** | Decenas de veces al día |
| **Prioridad** | Alta |
| **Preguntas pendientes** | — |
| **Estado** | Pendiente de validación |

---

### 6.6 Especificación CU-05: Registrar compra

| Campo | Detalle |
|---|---|
| **ID** | CU-05 |
| **Nombre** | Registrar compra |
| **Actor principal** | AC-01 Administrador |
| **Actores secundarios** | AC-03 Proveedor |
| **Descripción** | Permite registrar la mercadería que entrega un proveedor y aumentar el stock de los productos. |
| **Requisitos relacionados** | RF-11, RNF-04, RNF-10, RNF-12, RNF-15 |
| **Reglas de negocio** | — |
| **Precondiciones** | El Administrador inició sesión y los productos existen en el catálogo. |
| **Disparador** | El proveedor entrega la mercadería con su factura. |

**Flujo principal**

| Paso | Actor | Sistema |
|---|---|---|
| 1 | Entra a Compras y selecciona el proveedor. | Verifica que el proveedor esté registrado. |
| 2 | Ingresa productos, cantidades y costos de la factura. | Calcula el total de la compra. |
| 3 | Compara con la factura física y confirma. | Registra la compra con fecha y hora del servidor. |
| 4 | | Registra un movimiento de entrada por cada producto. |
| 5 | | Aumenta el stock, actualiza el costo y muestra la confirmación. |

**Flujos alternativos**

| ID | Paso de origen | Condición | Acciones |
|---|---|---|---|
| A1 | 1 | El proveedor no está registrado | Se registra en Contactos (CU-07) y se vuelve al paso 1. |

**Flujos de excepción**

| ID | Paso de origen | Situación de error | Respuesta del sistema |
|---|---|---|---|
| E1 | 3 | Los datos no coinciden con la factura física | El Administrador corrige los datos antes de confirmar. |
| E2 | 2 | Cantidad o costo inválido | Muestra advertencia y no permite continuar (RNF-12). |

| Campo | Detalle |
|---|---|
| **Postcondiciones** | La compra queda registrada y el stock aumentado. |
| **Frecuencia de uso** | Varias veces por semana |
| **Prioridad** | Alta |
| **Preguntas pendientes** | Q-03 (heredada) |
| **Estado** | Pendiente de validación |

---

### 6.7 Especificación CU-06: Registrar baja de inventario

| Campo | Detalle |
|---|---|
| **ID** | CU-06 |
| **Nombre** | Registrar baja de inventario |
| **Actor principal** | AC-01 Administrador |
| **Actores secundarios** | Ninguno |
| **Descripción** | Permite registrar bajas de productos por pérdida, rotura o deterioro, con su justificación. |
| **Requisitos relacionados** | RF-12, RF-22, RNF-10, RNF-12, RNF-15 |
| **Reglas de negocio** | RN-07 |
| **Precondiciones** | El Administrador inició sesión. |
| **Disparador** | Se detecta un producto dañado, roto o perdido. |

**Flujo principal**

| Paso | Actor | Sistema |
|---|---|---|
| 1 | Entra a Inventario y elige «Registrar baja». | Muestra el formulario de baja. |
| 2 | Busca el producto. | Muestra el stock actual. |
| 3 | Elige el motivo, la cantidad y escribe la justificación. | Valida que la cantidad no supere el stock y que haya justificación. |
| 4 | Confirma. | Registra el movimiento de salida y descuenta el stock. |
| 5 | | Muestra la confirmación. |

**Flujos alternativos**

| ID | Paso de origen | Condición | Acciones |
|---|---|---|---|
| A1 | 4 | El stock queda igual o menor al mínimo | El sistema genera la alerta de stock bajo (RF-09). |

**Flujos de excepción**

| ID | Paso de origen | Situación de error | Respuesta del sistema |
|---|---|---|---|
| E1 | 3 | Cantidad mayor al stock | Muestra el error y no registra la baja. |
| E2 | 3 | Falta la justificación | Exige la justificación antes de continuar (RN-07). |

| Campo | Detalle |
|---|---|
| **Postcondiciones** | La baja queda registrada con su motivo y el stock actualizado. |
| **Frecuencia de uso** | Pocas veces por semana |
| **Prioridad** | Media |
| **Preguntas pendientes** | — |
| **Estado** | Pendiente de validación |

---

### 6.8 Especificación CU-07: Gestionar contactos

| Campo | Detalle |
|---|---|
| **ID** | CU-07 |
| **Nombre** | Gestionar contactos |
| **Actor principal** | AC-02 Vendedor (también AC-01 Administrador) |
| **Actores secundarios** | AC-04 Cliente, AC-03 Proveedor |
| **Descripción** | Permite crear, consultar, actualizar y deshabilitar clientes y proveedores. |
| **Requisitos relacionados** | RF-24 (nuevo), RNF-03, RNF-04 |
| **Reglas de negocio** | RN-01 (por analogía: se deshabilita, no se borra) |
| **Precondiciones** | El usuario inició sesión. |
| **Disparador** | Se necesita un cliente para facturar o un proveedor para una compra. |

**Flujo principal**

| Paso | Actor | Sistema |
|---|---|---|
| 1 | Entra a Contactos y busca por cédula o RUC. | Busca el contacto. |
| 2 | | Indica que el contacto no existe. |
| 3 | Ingresa nombre, cédula/RUC, tipo (cliente o proveedor) y teléfono. | Valida los datos. |
| 4 | Confirma. | Guarda el contacto como activo. |
| 5 | | Muestra la confirmación. |

**Flujos alternativos**

| ID | Paso de origen | Condición | Acciones |
|---|---|---|---|
| A1 | 2 | El contacto ya existe | Muestra sus datos; el usuario puede actualizarlos o deshabilitarlo. |

**Flujos de excepción**

| ID | Paso de origen | Situación de error | Respuesta del sistema |
|---|---|---|---|
| E1 | 3 | Cédula o RUC inválido o duplicado | Muestra el error y no guarda. |

| Campo | Detalle |
|---|---|
| **Postcondiciones** | El contacto queda registrado o actualizado. |
| **Frecuencia de uso** | Varias veces al día |
| **Prioridad** | Media |
| **Preguntas pendientes** | Q-06, Q-10 |
| **Estado** | Pendiente de validación |

---

### 6.9 Especificación CU-08: Registrar venta

| Campo | Detalle |
|---|---|
| **ID** | CU-08 |
| **Nombre** | Registrar venta |
| **Actor principal** | AC-02 Vendedor |
| **Actores secundarios** | AC-04 Cliente, AC-05 SRI (por definir) |
| **Descripción** | Permite registrar una venta, cobrarla, emitir la factura y descontar el stock. |
| **Requisitos relacionados** | RF-15, RF-16, RF-18, RNF-04, RNF-05, RNF-06, RNF-09, RNF-10, RNF-15 |
| **Reglas de negocio** | RN-02, RN-03, RN-05 |
| **Precondiciones** | El Vendedor inició sesión y hay conexión a internet. |
| **Disparador** | Un cliente pide productos. |

**Flujo principal**

| Paso | Actor | Sistema |
|---|---|---|
| 1 | Selecciona el cliente o «Consumidor final». | Carga los datos del cliente. |
| 2 | Agrega productos y cantidades. | Verifica el stock de cada producto. |
| 3 | | Calcula subtotal, IVA y total ($ con dos decimales). |
| 4 | Registra el método de pago (efectivo, transferencia u otro). | Valida que el pago cubra el total. |
| 5 | Confirma la venta. | Emite la factura, descuenta el stock y muestra la confirmación. |

**Flujos alternativos**

| ID | Paso de origen | Condición | Acciones |
|---|---|---|---|
| A1 | 1 | El cliente no está registrado | Se registra en Contactos (CU-07). |
| A2 | 4 | Pago combinado | Se registran varios métodos hasta completar el total. |
| A3 | 5 | Anular una venta confirmada | Solo con nota de crédito y nunca a consumidor final (RN-02, RN-03). Por aclarar (Q-08). |

**Flujos de excepción**

| ID | Paso de origen | Situación de error | Respuesta del sistema |
|---|---|---|---|
| E1 | 2 | Stock insuficiente | Muestra la alerta y pide cambiar la cantidad. |
| E2 | 5 | El cliente no paga o desiste | Cancela la venta sin descontar el stock. |

| Campo | Detalle |
|---|---|
| **Postcondiciones** | La venta queda registrada, la factura emitida y el stock descontado. |
| **Frecuencia de uso** | 50 a 150 veces al día (estimado) |
| **Prioridad** | Alta |
| **Preguntas pendientes** | Q-07, Q-08, Q-09 |
| **Estado** | Pendiente de validación |

---

### 6.10 Especificación CU-09: Registrar gasto de caja

| Campo | Detalle |
|---|---|
| **ID** | CU-09 |
| **Nombre** | Registrar gasto de caja |
| **Actor principal** | AC-01 Administrador |
| **Actores secundarios** | AC-02 Vendedor (por confirmar, Q-06) |
| **Descripción** | Permite registrar los gastos pagados con dinero de la caja, separando insumos del local de compras de mercadería. |
| **Requisitos relacionados** | RF-19, RNF-04, RNF-06, RNF-10, RNF-12 |
| **Reglas de negocio** | RN-04 |
| **Precondiciones** | El usuario inició sesión. |
| **Disparador** | Se paga un gasto con dinero de la caja (vasos, fundas, limpieza, etc.). |

**Flujo principal**

| Paso | Actor | Sistema |
|---|---|---|
| 1 | Entra a Caja y elige «Registrar gasto». | Muestra el formulario. |
| 2 | Ingresa monto, concepto y comprobante. | Valida que el monto no supere el efectivo en caja. |
| 3 | Indica si es insumo del local o compra de mercadería. | Registra el tipo de gasto. |
| 4 | Confirma. | Registra el gasto con fecha y hora del servidor. |
| 5 | | Muestra la confirmación. |

**Flujos alternativos**

| ID | Paso de origen | Condición | Acciones |
|---|---|---|---|
| A1 | 3 | Es compra de mercadería | El sistema además registra un movimiento de inventario de entrada. |

**Flujos de excepción**

| ID | Paso de origen | Situación de error | Respuesta del sistema |
|---|---|---|---|
| E1 | 2 | Monto mayor al efectivo disponible | Muestra «Saldo insuficiente» y no registra el gasto. |

| Campo | Detalle |
|---|---|
| **Postcondiciones** | El gasto queda registrado y se descuenta del saldo de caja. |
| **Frecuencia de uso** | 1 a 5 veces al día |
| **Prioridad** | Media |
| **Preguntas pendientes** | Q-04 (heredada), Q-06 |
| **Estado** | Pendiente de validación |

---

### 6.11 Especificación CU-10: Realizar cierre de caja

| Campo | Detalle |
|---|---|
| **ID** | CU-10 |
| **Nombre** | Realizar cierre de caja |
| **Actor principal** | AC-01 Administrador |
| **Actores secundarios** | Ninguno |
| **Descripción** | Permite cerrar la caja del día comparando el efectivo real con el saldo calculado por el sistema. |
| **Requisitos relacionados** | RF-20, RF-18, RNF-06, RNF-10 |
| **Reglas de negocio** | — |
| **Precondiciones** | Hay ventas o gastos registrados en el día. |
| **Disparador** | Termina la jornada. |

**Flujo principal**

| Paso | Actor | Sistema |
|---|---|---|
| 1 | Elige «Cierre de caja». | Suma las ventas del día por método de pago. |
| 2 | | Suma los gastos del día. |
| 3 | | Calcula el saldo esperado (ventas − gastos). |
| 4 | Ingresa el efectivo contado. | Compara el efectivo con el saldo esperado. |
| 5 | Confirma el cierre. | Guarda el cierre y genera su reporte. |

**Flujos alternativos**

| ID | Paso de origen | Condición | Acciones |
|---|---|---|---|
| A1 | 4 | Hay diferencia (faltante o sobrante) | El Administrador registra la diferencia y una observación antes de cerrar. |

**Flujos de excepción**

| ID | Paso de origen | Situación de error | Respuesta del sistema |
|---|---|---|---|
| E1 | 1 | La caja del día ya fue cerrada | Muestra el cierre existente y no permite otro. |

| Campo | Detalle |
|---|---|
| **Postcondiciones** | La caja del día queda cerrada con su reporte. |
| **Frecuencia de uso** | 1 vez al día |
| **Prioridad** | Alta |
| **Preguntas pendientes** | Q-12 |
| **Estado** | Pendiente de validación |

---

### 6.12 Especificación CU-11: Generar reportes

| Campo | Detalle |
|---|---|
| **ID** | CU-11 |
| **Nombre** | Generar reportes |
| **Actor principal** | AC-01 Administrador |
| **Actores secundarios** | AC-02 Vendedor (solo reporte de ventas, por confirmar) |
| **Descripción** | Permite generar reportes de ventas, movimientos de inventario y compras por fechas y exportarlos a PDF o XLS. |
| **Requisitos relacionados** | RF-10, RF-17, RF-18, RF-22, RNF-07 |
| **Reglas de negocio** | RN-05 |
| **Precondiciones** | El usuario inició sesión y tiene permiso para el reporte. |
| **Disparador** | El Administrador necesita revisar ventas, inventario o compras. |

**Flujo principal**

| Paso | Actor | Sistema |
|---|---|---|
| 1 | Entra a Reportes y elige el tipo de reporte. | Verifica que el rol tenga permiso. |
| 2 | Selecciona el rango de fechas. | Consulta los datos del período. |
| 3 | | Muestra el reporte (con desglose por método de pago o por motivo de baja, según el tipo). |
| 4 | Elige exportar en PDF o XLS. | Genera el archivo. |
| 5 | Descarga el archivo. | Muestra la confirmación de descarga. |

**Flujos alternativos**

| ID | Paso de origen | Condición | Acciones |
|---|---|---|---|
| A1 | 4 | No necesita exportar | Termina después de ver el reporte en pantalla. |

**Flujos de excepción**

| ID | Paso de origen | Situación de error | Respuesta del sistema |
|---|---|---|---|
| E1 | 1 | El rol no tiene permiso | Muestra «Acceso denegado». |
| E2 | 2 | No hay datos en el rango | Muestra «Sin registros para las fechas elegidas». |

| Campo | Detalle |
|---|---|
| **Postcondiciones** | El usuario obtiene el reporte en pantalla o en archivo. |
| **Frecuencia de uso** | Diaria o semanal |
| **Prioridad** | Media |
| **Preguntas pendientes** | Q-05 (heredada) |
| **Estado** | Pendiente de validación |

---

## 7. Modelado de procesos de negocio

### 7.1 Propósito y convención

El modelado de procesos describe cómo se realiza el trabajo en la organización con apoyo del sistema. Cada proceso se representa con un diagrama de actividad en estilo BPMN 2.0: un pool por proceso, un carril por actor (cliente, proveedor, vendedor, administrador y sistema), un evento de inicio (verde), eventos de fin (rojos) y compuertas con X donde se toma una decisión. Se modelan 11 procesos, uno por cada caso de uso del catálogo, identificados como PR-01 a PR-11; para los procesos que ya existían de forma manual se indican además los problemas del proceso actual que el diagrama resuelve.

### 7.2 Elementos básicos de BPMN 2.0

| Elemento | Representación | Uso |
|---|---|---|
| **Evento de inicio** | Círculo de borde delgado | Indica dónde comienza el proceso |
| **Evento de fin** | Círculo de borde grueso | Indica dónde termina el proceso |
| **Evento intermedio** | Círculo de doble borde | Algo que ocurre durante el proceso (espera, mensaje, temporizador) |
| **Tarea / actividad** | Rectángulo de esquinas redondeadas | Trabajo que realiza un participante |
| **Compuerta exclusiva (XOR)** | Rombo con una X | Decisión: se sigue solo uno de los caminos |
| **Compuerta paralela (AND)** | Rombo con un signo + | Los caminos se ejecutan al mismo tiempo |
| **Flujo de secuencia** | Flecha continua | Orden de ejecución dentro de un mismo pool |
| **Flujo de mensaje** | Flecha discontinua | Comunicación entre pools (organizaciones distintas) |
| **Pool y carriles (lanes)** | Rectángulo dividido en franjas | Organización (pool) y roles o áreas responsables (carriles) |
| **Objeto de datos** | Hoja con esquina doblada | Documento o información que usa o produce una tarea |

### 7.3 Ejemplo de referencia

> *Figura 3. Ejemplo de proceso en BPMN 2.0 (solo como guía de notación).*
> Pool «Clínica (ejemplo)» con carriles Paciente y Recepción: el Paciente inicia y *Solicita cita*; Recepción *Revisa disponibilidad* y, en la compuerta «¿Hay horario?», si es **Sí** *Registra cita*, *Envía confirmación* y termina; si es **No**, el Paciente *Elige otra fecha* y vuelve a solicitar.

### 7.4 Inventario de procesos

| ID | Proceso | Objetivo | Dueño del proceso | Disparador | Resultado |
|---|---|---|---|---|---|
| PR-01 | Inicio de sesión | Permitir el ingreso solo a usuarios activos y mostrar únicamente los módulos que corresponden a su rol. | ST-01 | El usuario quiere entrar al sistema | Sesión iniciada con módulos según el rol |
| PR-02 | Venta | Registrar cada venta con su cobro y descontar el stock al instante. | ST-01 | El cliente pide productos | Venta facturada y stock actualizado |
| PR-03 | Compra | Registrar la mercadería recibida del proveedor y aumentar el stock con su costo. | ST-01 | Llega mercadería del proveedor o salta el aviso de reposición | Compra registrada y stock aumentado |
| PR-04 | Contactos | Mantener actualizados los datos de clientes y proveedores, evitando duplicados. | ST-01 | Se necesita un cliente o proveedor en una venta o compra | Contacto registrado, actualizado o deshabilitado |
| PR-05 | Cierre de caja | Cuadrar la caja diaria con las ventas y gastos registrados. | ST-01 | Fin de la jornada | Caja cerrada con su comprobante |
| PR-06 | Productos | Registrar y mantener el catálogo de productos con datos completos y código único. | ST-01 | Se necesita agregar un producto al catálogo | Producto guardado y listo para la venta |
| PR-07 | Ajuste de inventario | Registrar las bajas por daño, rotura o pérdida con su motivo y avisar cuando el stock llega al mínimo. | ST-01 | Producto dañado, roto o perdido | Baja registrada, stock actualizado y, si corresponde, alerta de reposición |
| PR-08 | Gasto de caja | Registrar los gastos de caja en el momento, separando insumos de mercadería. | ST-01 | Se paga un gasto con dinero de la caja | Gasto registrado y saldo de caja actualizado |
| PR-09 | Consulta de stock | Consultar la disponibilidad de un producto y avisar al administrador cuando debe reponerse. | ST-01 | Se necesita saber si hay un producto | Disponibilidad conocida y, si corresponde, aviso de reposición |
| PR-10 | Reportes | Obtener reportes por rango de fechas, en pantalla o en un archivo PDF o Excel. | ST-01 | Se necesita un reporte de ventas, caja o inventario | Reporte en pantalla o archivo descargado |
| PR-11 | Usuarios y permisos | Administrar las cuentas de usuario con su rol y permisos, sin borrar el historial. | ST-01 | Se necesita crear o cambiar una cuenta | Cuenta creada o actualizada con su rol |

---

### 7.5 Proceso PR-01: Inicio de sesión

| Campo | Detalle |
|---|---|
| **ID** | PR-01 |
| **Nombre** | Inicio de sesión |
| **Objetivo** | Permitir el ingreso solo a usuarios activos y mostrar únicamente los módulos que corresponden a su rol. |
| **Participantes (carriles)** | Vendedor / Administrador, Sistema |
| **Caso de uso relacionado** | CU-01 |
| **Eventos de fin** | Sesión iniciada; no ingresa; acceso denegado |

**Diagrama de actividad — PR-01** *(imagen en el PDF original)*

**Descripción del flujo:**
El usuario ingresa su usuario y contraseña y el sistema valida las credenciales. Si son incorrectas, muestra un error de acceso y el usuario decide si reintenta o termina sin ingresar. Si son correctas, el sistema consulta el estado del usuario: si no está activo, muestra acceso denegado y el proceso termina; si está activo, valida su rol y permisos y muestra solo los módulos permitidos, que el usuario pasa a usar.

---

### 7.6 Proceso PR-02: Venta

| Campo | Detalle |
|---|---|
| **ID** | PR-02 |
| **Nombre** | Venta |
| **Objetivo** | Registrar cada venta con su cobro y descontar el stock al instante. |
| **Participantes (carriles)** | Cliente, Vendedor, Sistema |
| **Caso de uso relacionado** | CU-08 (apoyado en CU-07 y CU-04) |
| **Eventos de fin** | Venta realizada; venta cancelada |

**Diagrama de actividad — PR-02** *(imagen en el PDF original)*

**Descripción del flujo:**
El cliente solicita productos; el vendedor busca y selecciona al cliente y agrega los productos y cantidades. El sistema verifica el stock disponible: si no es suficiente, muestra una alerta, el vendedor informa al cliente y este decide si acepta ajustar el pedido (vuelve a agregar productos) o cancela la venta. Si hay stock suficiente, el sistema genera la factura y el total, el vendedor cobra, el cliente realiza el pago y el sistema registra la venta y descuenta el stock. Finalmente el vendedor entrega los productos y la factura al cliente.

**Problemas del proceso actual que resuelve este diagrama:**

| ID | Problema del proceso actual | Cómo lo resuelve el diagrama (actividad) | CU / RF que lo soporta | Evidencia |
|---|---|---|---|---|
| P-01 | Ventas sin registrar en días de alta afluencia y en productos pequeños | Registrar venta y descontar stock | CU-08 / RF-15 | E05, E06 |
| P-02 | El stock se descuenta a mano al final del día | Registrar venta y descontar stock | CU-08 / RF-15, RNF-15 | E09 |
| P-03 | No se sabe si hay producto hasta buscarlo; se pierden ventas | Verificar stock disponible; ¿Stock suficiente? | CU-04 / RF-01, RF-09 | E01, E02 |

---

### 7.7 Proceso PR-03: Compra

| Campo | Detalle |
|---|---|
| **ID** | PR-03 |
| **Nombre** | Compra |
| **Objetivo** | Registrar la mercadería recibida del proveedor y aumentar el stock con su costo. |
| **Participantes (carriles)** | Proveedor, Administrador, Sistema |
| **Caso de uso relacionado** | CU-05 (apoyado en CU-07) |
| **Eventos de fin** | Compra registrada |

**Diagrama de actividad — PR-03** *(imagen en el PDF original)*

**Descripción del flujo:**
El proveedor entrega la mercadería y la factura. El administrador selecciona al proveedor; si no está registrado, lo registra en Contactos. Luego ingresa los productos, cantidades y costos y verifica si coinciden con la factura física: si no coinciden, los corrige antes de continuar. Con los datos correctos, el sistema registra la compra y el movimiento de inventario, aumenta el stock y actualiza el costo.

**Problemas del proceso actual que resuelve este diagrama:**

| ID | Problema del proceso actual | Cómo lo resuelve el diagrama (actividad) | CU / RF que lo soporta | Evidencia |
|---|---|---|---|---|
| P-01 | Los pedidos se hacen tarde, al ver la estantería vacía | Aviso de reposición (PR-09) | CU-04 / RF-08, RF-09 | E02, E10 |
| P-02 | Se compra a proveedores alternativos más caros | Seleccionar proveedor | CU-04 / RF-09 | E10 |
| P-03 | La mercadería recibida solo se anota en un cuaderno | Registrar compra y movimiento de inventario; Aumentar stock y actualizar costo | CU-05 / RF-11 | E01, E09 |

---

### 7.8 Proceso PR-04: Contactos

| Campo | Detalle |
|---|---|
| **ID** | PR-04 |
| **Nombre** | Contactos |
| **Objetivo** | Mantener actualizados los datos de clientes y proveedores, evitando duplicados. |
| **Participantes (carriles)** | Vendedor / Administrador, Sistema |
| **Caso de uso relacionado** | CU-07 |
| **Eventos de fin** | Contacto actualizado; sin cambios |

**Diagrama de actividad — PR-04** *(imagen en el PDF original)*

**Descripción del flujo:**
El usuario busca el contacto. Si no existe, ingresa sus datos y el sistema los valida y guarda. Si existe, el sistema muestra sus datos y el usuario decide si desea modificarlos: si no, el proceso termina sin cambios; si sí, modifica los datos o lo deshabilita y el sistema actualiza el contacto.

---

### 7.9 Proceso PR-05: Cierre de caja

| Campo | Detalle |
|---|---|
| **ID** | PR-05 |
| **Nombre** | Cierre de caja |
| **Objetivo** | Cuadrar la caja diaria con las ventas y gastos registrados. |
| **Participantes (carriles)** | Vendedor, Sistema |
| **Caso de uso relacionado** | CU-10 |
| **Eventos de fin** | Caja cerrada |

**Diagrama de actividad — PR-05** *(imagen en el PDF original)*

**Descripción del flujo:**
El vendedor inicia el cierre de caja. El sistema suma las ventas y los gastos del día y calcula el saldo esperado. El vendedor cuenta e ingresa el efectivo real y el sistema lo compara con el saldo esperado: si no coinciden, registra la diferencia. En ambos casos guarda el cierre de caja del día y el vendedor recibe el comprobante de cierre.

**Problemas del proceso actual que resuelve este diagrama:**

| ID | Problema del proceso actual | Cómo lo resuelve el diagrama (actividad) | CU / RF que lo soporta | Evidencia |
|---|---|---|---|---|
| P-01 | Las ventas se suman a mano desde el cuaderno | Sumar ventas del día | CU-10 / RF-20 | E05, E06 |
| P-02 | Las transferencias se revisan una por una en el celular | Sumar ventas del día; Calcular saldo esperado | CU-10 / RF-18 | RNF-05, RB-02 |
| P-03 | Las diferencias no se pueden explicar | Registrar diferencia | CU-10 / RF-20 | E07 |

---

### 7.10 Proceso PR-06: Productos

| Campo | Detalle |
|---|---|
| **ID** | PR-06 |
| **Nombre** | Productos |
| **Objetivo** | Registrar y mantener el catálogo de productos con datos completos y código único. |
| **Participantes (carriles)** | Administrador, Sistema |
| **Caso de uso relacionado** | CU-03 |
| **Eventos de fin** | Producto guardado; producto no guardado |

**Diagrama de actividad — PR-06** *(imagen en el PDF original)*

**Descripción del flujo:**
El administrador ingresa los datos del producto. El sistema verifica que los datos estén completos y que el código sea único: si no lo están, muestra un mensaje de error y el administrador decide si corrige los datos (vuelve a ingresarlos) o termina sin guardar. Si todo es correcto, el sistema calcula el precio de venta, guarda el producto y queda listo para la venta.

---

### 7.11 Proceso PR-07: Ajuste de inventario

| Campo | Detalle |
|---|---|
| **ID** | PR-07 |
| **Nombre** | Ajuste de inventario |
| **Objetivo** | Registrar las bajas por daño, rotura o pérdida con su motivo y avisar cuando el stock llega al mínimo. |
| **Participantes (carriles)** | Administrador, Sistema |
| **Caso de uso relacionado** | CU-06 (apoyado en CU-04) |
| **Eventos de fin** | Sin ajuste; stock normal; reposición avisada |

**Diagrama de actividad — PR-07** *(imagen en el PDF original)*

**Descripción del flujo:**
El administrador busca el producto dañado o roto y elige el motivo y la cantidad. El sistema valida que la cantidad no supere el stock actual: si la supera, muestra un error y el administrador decide si corrige la cantidad o termina sin ajuste. Si es válida, registra el movimiento y descuenta el stock; luego revisa si el stock quedó en el mínimo o por debajo. Si es así, genera una alerta de reposición que recibe el administrador; si no, el proceso termina con el stock normal.

**Problemas del proceso actual que resuelve este diagrama:**

| ID | Problema del proceso actual | Cómo lo resuelve el diagrama (actividad) | CU / RF que lo soporta | Evidencia |
|---|---|---|---|---|
| P-01 | Las bajas se avisan de palabra y a veces no se anotan | Elegir motivo y cantidad | CU-06 / RF-12, RN-07 | E01 |
| P-02 | Los faltantes se detectan revisando las estanterías a ojo | ¿Stock ≤ stock mínimo?; Generar alerta de reposición | CU-04 / RF-09 | E02, E04 |
| P-03 | No hay desglose de pérdidas por rotura o deterioro | Registrar movimiento y descontar stock | CU-11 / RF-22 | RF-22 (v0.1) |

---

### 7.12 Proceso PR-08: Gasto de caja

| Campo | Detalle |
|---|---|
| **ID** | PR-08 |
| **Nombre** | Gasto de caja |
| **Objetivo** | Registrar los gastos de caja en el momento, separando insumos de mercadería. |
| **Participantes (carriles)** | Vendedor / Administrador, Sistema |
| **Caso de uso relacionado** | CU-09 |
| **Eventos de fin** | Gasto registrado; gasto sin inventario; gasto cancelado |

**Diagrama de actividad — PR-08** *(imagen en el PDF original)*

**Descripción del flujo:**
El usuario ingresa el monto, el concepto y el comprobante. El sistema verifica que el monto no supere el efectivo en caja: si lo supera, muestra saldo insuficiente y el usuario decide si corrige el monto o cancela el gasto. Si es válido, registra el gasto de caja y pregunta si afecta al inventario: si sí (compra de mercadería), registra además el movimiento de inventario; si no (insumos), el proceso termina como gasto sin inventario.

**Problemas del proceso actual que resuelve este diagrama:**

| ID | Problema del proceso actual | Cómo lo resuelve el diagrama (actividad) | CU / RF que lo soporta | Evidencia |
|---|---|---|---|---|
| P-01 | Los gastos se anotan de memoria al final del día | Registrar gasto de caja | CU-09 / RF-19 | E07 |
| P-02 | Insumos y mercadería se mezclan en la caja | ¿Afecta al inventario? | CU-09 / RF-19, RN-04 | RB-04, Q-04 |
| P-03 | Los comprobantes no se guardan de forma ordenada | Ingresar monto, concepto y comprobante | CU-09 / RF-19 | E07 |

---

### 7.13 Proceso PR-09: Consulta de stock

| Campo | Detalle |
|---|---|
| **ID** | PR-09 |
| **Nombre** | Consulta de stock |
| **Objetivo** | Consultar la disponibilidad de un producto y avisar al administrador cuando debe reponerse. |
| **Participantes (carriles)** | Vendedor, Sistema, Administrador |
| **Caso de uso relacionado** | CU-04 |
| **Eventos de fin** | Stock suficiente; reposición avisada |

**Diagrama de actividad — PR-09** *(imagen en el PDF original)*

**Descripción del flujo:**
El vendedor busca el producto y el sistema muestra su stock actual y su stock mínimo. Si el stock es mayor que el mínimo, el proceso termina con stock suficiente. Si es igual o menor, el sistema genera un aviso de reposición que recibe el administrador, quien debe reponer el producto.

---

### 7.14 Proceso PR-10: Reportes

| Campo | Detalle |
|---|---|
| **ID** | PR-10 |
| **Nombre** | Reportes |
| **Objetivo** | Obtener reportes por rango de fechas, en pantalla o en un archivo PDF o Excel. |
| **Participantes (carriles)** | Vendedor / Administrador, Sistema |
| **Caso de uso relacionado** | CU-11 |
| **Eventos de fin** | Acceso denegado; solo en pantalla; archivo descargado |

**Diagrama de actividad — PR-10** *(imagen en el PDF original)*

**Descripción del flujo:**
El usuario elige el reporte y el sistema comprueba si su rol tiene permiso: si no lo tiene, muestra acceso denegado y el proceso termina. Si lo tiene, el usuario selecciona el rango de fechas y el sistema consulta los datos, genera el reporte y lo muestra en pantalla. Si el usuario desea exportarlo, elige el formato (PDF o Excel) y el sistema genera y descarga el archivo; si no, el proceso termina con el reporte solo en pantalla.

---

### 7.15 Proceso PR-11: Usuarios y permisos

| Campo | Detalle |
|---|---|
| **ID** | PR-11 |
| **Nombre** | Usuarios y permisos |
| **Objetivo** | Administrar las cuentas de usuario con su rol y permisos, sin borrar el historial. |
| **Participantes (carriles)** | Administrador, Sistema |
| **Caso de uso relacionado** | CU-02 |
| **Eventos de fin** | Usuario actualizado; usuario no creado; sin cambios |

**Diagrama de actividad — PR-11** *(imagen en el PDF original)*

**Descripción del flujo:**
El administrador ingresa los datos, el rol y los permisos del usuario. Si el usuario ya existe, el sistema muestra «usuario duplicado» y el administrador decide si corrige los datos o termina sin crear el usuario. Si no existe, el sistema asigna el rol y los permisos y guarda el usuario como activo. Después, si el administrador desea editar o deshabilitar un usuario, modifica sus datos o permisos y el sistema actualiza el registro sin borrar el historial; si no, el proceso termina sin cambios.

---

## 8. Matriz de trazabilidad Requisito → Caso de uso → Proceso

Recorrido: Necesidad → Requisito → Caso de uso → Proceso. Permite comprobar que **ningún requisito quede sin modelar** y que **ningún caso de uso carezca de respaldo**.

| Requisito | Tipo | Caso de uso | Actor | Proceso (actividad) | Estado |
|---|---|---|---|---|---|
| RF-01 | Funcional | CU-04 | AC-02 | PR-09 (Mostrar stock actual y stock mínimo); PR-02 (Verificar stock disponible) | Pendiente |
| RF-02 | Funcional | CU-03 | AC-01 | PR-06 (Ingresar datos del producto) | Pendiente |
| RF-03 | Funcional | CU-03 | AC-01 | PR-06 (Ingresar datos del producto) | Pendiente |
| RF-04 | Funcional | CU-03 | AC-01 | PR-06 (Ingresar datos del producto) | Pendiente |
| RF-05 | Funcional | — | — | — | Rechazado |
| RF-06 | Funcional | CU-03 | AC-01 | PR-06 (Ingresar datos del producto) | Pendiente |
| RF-07 | Funcional | CU-03 | AC-01 | PR-06 (Calcular precio de venta); PR-02 (Generar factura y total) | Pendiente |
| RF-08 | Funcional | CU-03 | AC-01 | PR-06 (Ingresar datos del producto); PR-09 (Generar aviso de reposición) | Pendiente |
| RF-09 | Funcional | CU-04 | AC-02 | PR-09 (¿Stock ≤ stock mínimo?); PR-07 (¿Stock ≤ stock mínimo?) | Pendiente |
| RF-10 | Funcional | CU-11 | AC-01 | PR-10 (Consultar datos y generar reporte) | Pendiente |
| RF-11 | Funcional | CU-05 | AC-01 | PR-03 (Registrar compra y movimiento de inventario) | Pendiente |
| RF-12 | Funcional | CU-06 | AC-01 | PR-07 (Registrar movimiento y descontar stock) | Pendiente |
| RF-13 | Funcional | — | — | — | Pendiente de aclaración |
| RF-14 | Funcional | CU-02 | AC-01 | PR-01 (Validar rol y permisos); PR-11 (Asignar rol y permisos) | Pendiente |
| RF-15 | Funcional | CU-08 | AC-02 | PR-02 (Registrar venta y descontar stock) | Pendiente |
| RF-16 | Funcional | CU-08 | AC-02 | PR-02 (Fin: venta cancelada); anulación sin modelar (Q-08) | Pendiente de aclaración |
| RF-17 | Funcional | CU-11 | AC-01 | PR-10 (Mostrar reporte en pantalla) | Pendiente |
| RF-18 | Funcional | CU-08, CU-10, CU-11 | AC-01 | PR-02 (Cobrar al cliente); PR-05 (Sumar ventas del día) | Pendiente |
| RF-19 | Funcional | CU-09 | AC-01 | PR-08 (Registrar gasto de caja) | Pendiente |
| RF-20 | Funcional | CU-10 | AC-01 | PR-05 (Guardar cierre de caja del día) | Pendiente |
| RF-21 | Funcional | CU-01 | AC-02 | PR-01 (Validar credenciales) | Pendiente |
| RF-22 | Funcional | CU-06, CU-11 | AC-01 | PR-07 (Registrar movimiento y descontar stock); PR-10 (Consultar datos y generar reporte) | Pendiente |
| RF-23 | Funcional | CU-02 | AC-01 | PR-11 (Guardar usuario como activo) | Pendiente |
| RF-24 | Funcional | CU-07 | AC-02 | PR-02 (Buscar y seleccionar cliente); PR-03 (Registrar proveedor en Contactos); PR-04 (Validar y guardar contacto) | Pendiente |
| RNF-02 | No funcional | CU-04 | — | PR-09 | Pendiente |
| RNF-03 | No funcional | CU-03, CU-04 | — | — | Pendiente |
| RNF-05 | No funcional | CU-08 | — | PR-02 | Pendiente |
| RNF-09 | No funcional | CU-04, CU-08 | — | PR-02, PR-09 | Pendiente |
| RNF-12 | No funcional | CU-03, CU-05, CU-06, CU-09 | — | — | Pendiente |
| RNF-13 | No funcional | CU-01 | — | — | Pendiente |
| RNF-14 | No funcional | CU-01, CU-02 | — | — | Pendiente |
| RNF-15 | No funcional | CU-05, CU-06, CU-08 | — | PR-02, PR-03, PR-07 | Pendiente |
| RN-01 | Regla de negocio | CU-03 | — | — | Pendiente |
| RN-02 | Regla de negocio | CU-08 | — | PR-02 | Pendiente |
| RN-03 | Regla de negocio | CU-08 | — | PR-02 | Pendiente |
| RN-04 | Regla de negocio | CU-09 | — | PR-08 (¿Afecta al inventario?) | Pendiente |
| RN-05 | Regla de negocio | CU-01, CU-02 | — | Todos | Pendiente |
| RN-06 | Regla de negocio | CU-03 | — | — | Pendiente |
| RN-07 | Regla de negocio | CU-06 | — | PR-07 (Elegir motivo y cantidad) | Pendiente |

### 8.1 Matriz de cobertura (requisitos funcionales vs. casos de uso)

Una fila sin marcas indica un requisito sin modelar; una columna sin marcas, un caso de uso sin respaldo.

| RF \ CU | CU-01 | CU-02 | CU-03 | CU-04 | CU-05 | CU-06 | CU-07 | CU-08 | CU-09 | CU-10 | CU-11 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| RF-01 | | | | X | | | | | | | |
| RF-02 | | | X | | | | | | | | |
| RF-03 | | | X | | | | | | | | |
| RF-04 | | | X | | | | | | | | |
| RF-05 | | | | | | | | | | | |
| RF-06 | | | X | | | | | | | | |
| RF-07 | | | X | | | | | | | | |
| RF-08 | | | X | | | | | | | | |
| RF-09 | | | | X | | | | | | | |
| RF-10 | | | | | | | | | | | X |
| RF-11 | | | | | X | | | | | | |
| RF-12 | | | | | | X | | | | | |
| RF-13 | | | | | | | | | | | |
| RF-14 | | X | | | | | | | | | |
| RF-15 | | | | | | | | X | | | |
| RF-16 | | | | | | | | X | | | |
| RF-17 | | | | | | | | | | | X |
| RF-18 | | | | | | | | X | | X | X |
| RF-19 | | | | | | | | | X | | |
| RF-20 | | | | | | | | | | X | |
| RF-21 | X | | | | | | | | | | |
| RF-22 | | | | | | X | | | | | X |
| RF-23 | | X | | | | | | | | | |
| RF-24 | | | | | | | X | | | | |

---

## 9. Preguntas y ambigüedades pendientes

La numeración continúa la del documento v0.1.

| ID | Elemento relacionado | Duda / ambigüedad | Pregunta para el stakeholder | Estado |
|---|---|---|---|---|
| Q-06 | CU-07, CU-09 / RN-05 | RN-05 limita al vendedor a facturar y consultar, pero en los casos de uso también registra gastos y clientes. | ¿El vendedor puede registrar gastos de caja y crear clientes? | Pendiente |
| Q-07 | CU-08 | No está definida la integración con el SRI. | ¿La factura debe ser electrónica y autorizada por el SRI, o se usará otro sistema de facturación? | Pendiente |
| Q-08 | CU-08 / RF-16 | No está claro quién puede anular una venta ni hasta cuándo. | ¿Quién puede anular una venta y en qué plazo? | Pendiente |
| Q-09 | PR-02 / RF-18 | No se conocen todos los métodos de pago. | ¿Qué métodos de pago se aceptan y se permiten pagos combinados? | Pendiente |
| Q-10 | CU-07 | No se sabe si es obligatorio registrar al cliente. | ¿Las ventas son siempre a consumidor final o se registran clientes con datos? | Pendiente |
| Q-11 | CU-01 | No se definió qué pasa tras varios intentos fallidos de inicio de sesión. | ¿Se debe bloquear la cuenta tras 3 intentos fallidos? | Pendiente |
| Q-12 | CU-10 / PR-05 | No se sabe si la caja inicia el día con un fondo. | ¿La caja empieza con un monto base que se debe considerar en el cierre? | Pendiente |

---

## 10. Cambios respecto al documento v0.1

| Requisito | Tipo de cambio | Descripción del cambio | Motivo (CU / PR / Q) |
|---|---|---|---|
| RF-23 | Nuevo (renumeración) | «Gestionar cuentas de usuarios y sus roles» estaba duplicado con el número RF-08. | CU-02 |
| RF-24 | Nuevo | El sistema deberá permitir crear, consultar, actualizar y deshabilitar contactos (clientes y proveedores). | CU-07, CU-05, CU-08 |
| RF-05 | Eliminado | Eliminar productos de forma permanente (rechazado por la stakeholder). | CU-03, RN-01 |
| RF-18 | Modificado | Las ventas por método de pago se usan también en el cierre de caja. | CU-10, PR-05 |

---

## 11. Herramientas sugeridas

| Herramienta | Uso recomendado | Licencia |
|---|---|---|
| **draw.io (diagrams.net)** | Diagramas de casos de uso y BPMN | Gratuita, en línea y de escritorio |
| **Bizagi Modeler** | Modelado BPMN 2.0 y documentación de procesos | Gratuita (requiere registro) |
| **StarUML / Visual Paradigm CE** | Diagramas UML de casos de uso | Gratuita para uso educativo / no comercial |
| **Lucidchart** | Diagramas colaborativos en línea | Plan gratuito limitado |

---

## 12. Observaciones del equipo

Aspectos que requieren aclaración o validación durante la próxima sesión con el stakeholder:

- Validar con la stakeholder los 11 casos de uso y los 11 diagramas de actividad (procesos).
- Aclarar los permisos del vendedor frente a RN-05: gastos, contactos y reportes (Q-06).
- Definir la integración con el SRI para la facturación (Q-07).
- Confirmar los nuevos requisitos RF-23 y RF-24, y corregir en el diagrama de casos de uso los nombres sin verbo y los actores secundarios faltantes.

---

## 13. Resumen de la versión 0.2

| Elemento | Cantidad | Estado |
|---|---|---|
| Actores | 5 | Pendiente de validación |
| Casos de uso | 11 | Pendiente de validación |
| Especificaciones de casos de uso | 11 | Pendiente de validación |
| Diagramas de actividad (procesos) | 11 | Pendiente de validación |
| Requisitos sin caso de uso asociado | 2 (RF-05 rechazado, RF-13 pendiente) | Pendiente de validación |
| Preguntas pendientes | 7 nuevas (Q-06 a Q-12) + 5 heredadas | Pendiente de validación |
