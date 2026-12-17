# Estimación del Esfuerzo de Desarrollo v0.1

**EDT con PERT y Puntos de Caso de Uso**

**Pontificia Universidad Católica del Ecuador, Sede Ambato**
Escuela de Hábitat, Infraestructura y Creatividad · Carrera de Sistemas de Información

| Campo | Valor |
|---|---|
| Proyecto | Inventario E35 |
| Cliente | Licoreria E35 |
| Asignatura | Ingeniería de Requerimientos |
| Nivel y paralelo | Tercero "A" |
| Resultado de aprendizaje | RdA3 |
| Equipo | Numero 1 |
| Integrantes | Gabriel Guambo, Katherine Santamaría, Paula Camacho, Misael Quishpe, Naomi Vallejo y Doménica Viscarra |
| Versión | 0.1 |
| Fecha | [16/12/2026] |
| Docente | Ing. Alex Mora. Mg. |
| Periodo académico | 2PO2026 |

> **Cómo usar esta plantilla.** Los bloques **Qué hacer** indican la tarea de cada sección y los bloques **Ejemplo** muestran cómo se resolvió con el caso Movimiento Vital visto en clase. Bórrenlos al terminar. Todo lo que está entre corchetes `[...]` debe reemplazarse por contenido del equipo.

---

## Control de versiones

| Versión | Fecha | Autor | Descripción del cambio | Tarea Jira |
|---|---|---|---|---|
| 0.1 | [16/12/2026] | [Naomi Vallejo] | Elaboracion inicial del documento: Punto 1: Introduccion y Punto 2: Insumos de la estimación | [IR1-51] |
| | | | | |
| 0.1 | [16/12/2026] | [Misael Quishpe] | Elaboración de los puntos 5 y 6 | [IR1-53] |
| 0.1 | [16/12/2026] | [Paula Camacho] | Revisión del documento de estimación de esfuerzo. | [IRI-27] |
| 0.1 | [16/12/2026] | [Gabriel Guambo] |  Elaboración de las secciones 3 y 4. | [IR1-52] |
---

## 1. Introducción

### 1.1 Propósito

El presente documento tiene el proposito de estimar el esfuerzo de desarrollo, expresado en horas y personas del sisema Inventario E35 que fue propuesto para la Licoreria E35, local ubicado en Riobamba - Ecuador. La estimacion se realizara mediantes las siguientes tecnicas independientes: la estructura de Desglose del Trabajo con una estimacion de tres puntos (EDT con PERT) y los Puntos de Caso de Uso (UCP). Los resultados van a formar parte de la prueba economica y del cronograma del Estudio de Prefactibilidad ayudando a evaluar los recursos y el tiempo que sea necesario para la construccion de la solucion propuesta.

### 1.2 Alcance de la estimación

La alternativa para el desarrollo de una aplicacion web para la gestion de inventario de la licoreria E35 que sea accesible desde telefonos moviles y una Laptop mediante la conexión a internet, la estimación y la construcción abarca la solucion planteada en lso requisitos y modelos de casos de uso.

Se contemplan los siguientes módulos:

| Módulo | Funcionalidades consideradas |
| :--- | :--- |
| Administración y acceso | Inicio de sesión, gestión de usuarios, roles y permisos. |
| Inventario | Gestión de productos y categorías, consulta de existencias, mínimos de stock, movimientos, bajas, inventario inicial y ajustes. |
| Compras | Registro de mercadería recibida y factura del proveedor, cantidades, costos y referencia del último precio de compra. |
| Ventas | Registro interno de ventas, actualización de existencias, pagos combinados y cálculo de vuelto. |
| Contactos | Registro y actualización de clientes y proveedores. |
| Caja y gastos | Registro de gastos, gestión de caja por jornada, conteo por denominaciones y registro de sobrantes o faltantes. |
| Reportes | Consulta y exportación de información operativa de productos, movimientos, ventas, compras, contactos y caja. |
| Devoluciones y anulaciones | Devoluciones a proveedores y clientes, y anulación de ventas conservando el historial, sujetas a las reglas pendientes de validación. |

Quedan fuera del alcance confirmado lo siguiente:
-Ventas en línea
-Integracion del sistema con proveedores
-Facturacion electrónica y las declaraciones ante el SRI
-Estados financieros
-Operaciones sin la conexión a internet
-Integraciones con WhatsApp o bancos


### 1.3 Documentos de referencia

| Documento | Versión | Ubicación en el repositorio |
|---|---|---|
| Documento de Requisitos | [v0.3] | [EquipoN1_Documento_Requisitos_v0.3] |
| Modelo de casos de uso y especificaciones | [v0.3] | [EquipoN1_CasosUso_Procesos_v0.3] |
| Documentos de Elicitación de Requerimientos | [v0.3] | [Documento de elicitacion Version 0.3] |
| Project Charter | [v0.01] | [Project_Charter] |
| Estudio de Prefactibilidad | [v0.1] | [Estudio de Prefactibilidad v0.1] |

---

## 2. Insumos de la estimación

### 2.1 Casos de uso del sistema

| ID | Caso de uso | Actor principal |
|---|---|---|
| [CU-01] | Iniciar sesión | Administrador/Vendedor |
| [CU-02] | Gestionar usuarios y permisos | Administrador |
| [CU-03] | Gestionar productos | Administrador |
| [CU-04] | Consultar stock | Administrador/Vendedor |
| [CU-05] | Registrar compra | Administrador  |
| [CU-06] | Registrar baja de inventario | Administrador |
| [CU-07] | Gestionar contactos | Administrador |
| [CU-08] | Registrar venta | Administrador/Venta |
| [CU-09] | Registrar gasto de caja | Administrador |
| [CU-10] | Realizar cierre de caja | Administrador |
| [CU-11] | Generar reportes | Administrador |
| [CU-12] | Registrar inventario inicial y ajustes | Administrador |
| [CU-13] | Registrar devolución a proveedor | Administrador |
| [CU-14] | Anular venta registrada | Administrador |
| [CU-15] | Registrar devolución de cliente | Administrador |

### 2.2 Actores del sistema

| Actor | Descripción y forma de interactuar con el sistema |
|---|---|
| [Administrador - AC -01] | Persona que va a interactuar con todos los modulos teniendo un acceso total para configuracion y autorizacion de operaciones que estan restringidas |
| [Vendedor - AC -02] | Persona que va a interacturar con modulos designados sin el acceso o permisos totales que dispone el administrador |

Los siguientes actores no se incorporan dentro del sistema pero se manteiene como un contexto del mismo:

| Actor | Descripción y forma de interactuar con el sistema |
|---|---|
| [Cliente - AC -03] | Persona que va a solicitar un prducto del negocio, el cual puede pagar o devolver mercaderia |
| [Proveedor - AC -04] | Persona que entrega mercaderia y documentos de respaldo como la factura. |
| [SRI - AC -05] | Servicio externo utilizado para facturas electronicas |

### 2.3 Supuestos generales

1. Plaraforma: Se considera una aplicación web el cual puede ser utilizada desde un telefono movil y laptops
2. Conectividad: El funcionamiento de la aplicacion web necesita de conexión a internet fijo y estable ya que ningun modulo se opera sin la conexion a internet
3. Equipo: 

| Integrante | Rol documentado |
| :--- | :--- |
| Gabriel Guambo | Scrum Master |
| Naomi Vallejo | Tester / Product Owner |
| Katherine Santamaría | Backend |
| Paula Camacho | Frontend |
| Misael Quishpe | Full Stack |
| Doménica Viscarra | Diseñadora UX/UI |

4. Usuarios previstos: Se tiene en cuenta 4 usuarios previstos, una cuenta de administradora y 3 de vendedores con una organizacion inicial formada
5. Calidad: La solucion propuesta ebe tener una interfaz de facil acceso, conservacion del historial y la estabilidad entre ventas, compras, inventario y caja
6. Disponibilidad: La aplicacion web requere que durante las 24 horas de los 7 dias de la semana este disponible para los usuarios previstos
7. Datos iniciales: la cantidad de producto inicial es de un total de 223 productos activos y el stock de cada uno de ellos es diferente debido a las ventas de cada producto
8. Reglas de operación: El precio que maneja el negocio es el ultimo costo de compra, el cierre de caja, la restriccion de cambios de precio solo puede ser usada o modificada por la cuenta de Administradolr
9. Reportes: La exportacion de la informacion de los reportes es medianre archivos de PDF y Excel segun la eleccion del usuario Administrador
10. Estabilidad del alcance: La estimacion se considera de forma estable el alcance de las validaciones de caso de uso, permisos y reglas del negocio con posteriores cambios o validaciones se requerira una revision y actualizacion del esfuerzo estimado.

## 3. Estructura de desglose del trabajo (EDT)

Para estructurar el trabajo completo del sistema Inventario E35 se aplican la regla del 100 % (incluyendo módulos funcionales y tareas transversales), la descomposición en paquetes de trabajo acotados entre 8 y 80 horas, y la trazabilidad directa con los 15 casos de uso (CU-01 a CU-15).

### 3.1 Estructura jerárquica

La EDT se organiza en tres niveles: proyecto, fases o módulos, y tareas estimables.

1. Sistema Inventario E35
   - 1.1 Análisis y diseño detallado
     - 1.1.1 Análisis de requisitos y reglas
     - 1.1.2 Diseño UX/UI
   - 1.2 Arquitectura y base de datos
     - 1.2.1 Modelo de datos
     - 1.2.2 Arquitectura y entorno base
   - 1.3 Acceso, usuarios y permisos (CU-01, CU-02)
     - 1.3.1 Inicio de sesión
     - 1.3.2 Usuarios, roles y permisos
   - 1.4 Productos y consulta de stock (CU-03, CU-04)
     - 1.4.1 Catálogo de productos
     - 1.4.2 Categorías y precios
     - 1.4.3 Consulta y búsqueda de stock
     - 1.4.4 Alertas de stock mínimo
   - 1.5 Compras y devolución a proveedor (CU-05, CU-13)
     - 1.5.1 Registro de compras
     - 1.5.2 Condición de pago y efectos
     - 1.5.3 Devolución a proveedor
   - 1.6 Bajas, inventario inicial y ajustes (CU-06, CU-12)
     - 1.6.1 Registro de bajas
     - 1.6.2 Inventario inicial
     - 1.6.3 Ajustes de inventario
   - 1.7 Contactos (CU-07)
     - 1.7.1 Clientes
     - 1.7.2 Proveedores
   - 1.8 Ventas, anulación y devoluciones (CU-08, CU-14, CU-15)
     - 1.8.1 Carrito y validación de stock
     - 1.8.2 Pagos combinados y vuelto
     - 1.8.3 Confirmación y movimientos
     - 1.8.4 Comprobante y consulta de ventas
     - 1.8.5 Anulación de ventas
     - 1.8.6 Devolución de cliente
   - 1.9 Gastos y cierre de caja (CU-09, CU-10)
     - 1.9.1 Gastos de caja
     - 1.9.2 Jornadas de caja
     - 1.9.3 Arqueo por denominaciones
     - 1.9.4 Cierre y apertura automática
   - 1.10 Reportes y pantalla de inicio (CU-11)
     - 1.10.1 Consultas y filtros
     - 1.10.2 Exportación a PDF y Excel
     - 1.10.3 Pantalla de inicio
   - 1.11 Seguridad, protección de datos y respaldos
     - 1.11.1 Seguridad y datos personales
     - 1.11.2 Respaldos y restauración
   - 1.12 Pruebas y corrección
     - 1.12.1 Diseño de casos de prueba
     - 1.12.2 Pruebas funcionales
     - 1.12.3 Pruebas de integración y roles
     - 1.12.4 Corrección y aceptación
   - 1.13 Migración y despliegue
     - 1.13.1 Migración de datos iniciales
     - 1.13.2 Despliegue a producción
   - 1.14 Capacitación
     - 1.14.1 Capacitación y manual
   - 1.15 Gestión del proyecto
     - 1.15.1 Planificación
     - 1.15.2 Seguimiento Scrum
     - 1.15.3 Validación y cierre

### 3.2 Diccionario de la EDT

| Código | Tarea | Descripción | Casos de uso | Entregable |
|---|---|---|---|---|
| 1.1.1 | Análisis de requisitos y reglas | Resolver preguntas pendientes (Q-06 a Q-20) y validar flujos. | Transversal | Requisitos validados |
| 1.1.2 | Diseño UX/UI | Flujos y prototipos para teléfono y portátil. | Transversal | Prototipos UX/UI |
| 1.2.1 | Modelo de datos | Tablas, relaciones e integridad. | Transversal | Modelo y scripts de base de datos |
| 1.2.2 | Arquitectura y entorno base | Proyecto Django, PostgreSQL y repositorio. | Transversal | Proyecto base |
| 1.3.1 | Inicio de sesión | Autenticación, estado de cuenta y sesión. | CU-01, CU-02 | Acceso funcional |
| 1.3.2 | Usuarios, roles y permisos | Alta, edición, deshabilitación y matriz de permisos. | CU-01, CU-02 | Módulo de usuarios |
| 1.4.1 | Catálogo de productos | Alta, edición y desactivación. | CU-03, CU-04 | Módulo de productos |
| 1.4.2 | Categorías y precios | Categorías, último costo y precio público. | CU-03, CU-04 | Gestión de precios |
| 1.4.3 | Consulta y búsqueda de stock | Búsqueda por nombre, código o categoría. | CU-03, CU-04 | Vista de inventario |
| 1.4.4 | Alertas de stock mínimo | Resaltado y aviso de reposición. | CU-03, CU-04 | Alertas de stock |
| 1.5.1 | Registro de compras | Proveedor, factura, cantidades y costos. | CU-05, CU-13 | Formulario de compras |
| 1.5.2 | Condición de pago y efectos | Contado o crédito, entrada de stock y último costo. | CU-05, CU-13 | Lógica de compras |
| 1.5.3 | Devolución a proveedor | Salida respaldada con nota de crédito. | CU-05, CU-13 | Módulo de devolución |
| 1.6.1 | Registro de bajas | Motivo, cantidad y descuento de stock. | CU-06, CU-12 | Módulo de bajas |
| 1.6.2 | Inventario inicial | Carga por conteo físico. | CU-06, CU-12 | Módulo de inventario inicial |
| 1.6.3 | Ajustes de inventario | Diferencias y movimientos justificados. | CU-06, CU-12 | Módulo de ajustes |
| 1.7.1 | Clientes | Búsqueda, registro y edición. | CU-07 | Módulo de clientes |
| 1.7.2 | Proveedores | Registro, categorías y deshabilitación. | CU-07 | Módulo de proveedores |
| 1.8.1 | Carrito y validación de stock | Selección de productos, cantidades y totales. | CU-08, CU-14, CU-15 | Pantalla de venta |
| 1.8.2 | Pagos combinados y vuelto | Efectivo, transferencia y tarjeta. | CU-08, CU-14, CU-15 | Módulo de cobro |
| 1.8.3 | Confirmación y movimientos | Venta, stock y caja de forma consistente. | CU-08, CU-14, CU-15 | Lógica transaccional |
| 1.8.4 | Comprobante y consulta de ventas | Registro interno e historial. | CU-08, CU-14, CU-15 | Comprobante interno |
| 1.8.5 | Anulación de ventas | Reversión autorizada sin duplicar. | CU-08, CU-14, CU-15 | Módulo de anulación |
| 1.8.6 | Devolución de cliente | Inspección, destino y resolución. | CU-08, CU-14, CU-15 | Módulo de devolución |
| 1.9.1 | Gastos de caja | Egresos y vínculo con compras. | CU-09, CU-10 | Módulo de gastos |
| 1.9.2 | Jornadas de caja | Apertura, fondo y cruce de medianoche. | CU-09, CU-10 | Control de jornada |
| 1.9.3 | Arqueo por denominaciones | Conteo y cálculo de diferencias. | CU-09, CU-10 | Pantalla de arqueo |
| 1.9.4 | Cierre y apertura automática | Cierre, reporte y nueva caja. | CU-09, CU-10 | Módulo de cierre |
| 1.10.1 | Consultas y filtros | Reportes por tipo, fecha y jornada. | CU-11 | Reportes en pantalla |
| 1.10.2 | Exportación a PDF y Excel | Archivos con los mismos datos y filtros. | CU-11 | Exportadores |
| 1.10.3 | Pantalla de inicio | Resumen y accesos según el rol. | CU-11 | Pantalla de inicio |
| 1.11.1 | Seguridad y datos personales | Protección de datos y acceso. | Transversal | Controles de seguridad |
| 1.11.2 | Respaldos y restauración | Copias y prueba de restauración. | Transversal | Respaldo verificado |
| 1.12.1 | Diseño de casos de prueba | Casos por flujo principal y alterno. | Transversal | Matriz de pruebas |
| 1.12.2 | Pruebas funcionales | Ejecución por módulo. | Transversal | Resultados de pruebas |
| 1.12.3 | Pruebas de integración y roles | Consistencia stock, ventas, caja y permisos. | Transversal | Informe de integración |
| 1.12.4 | Corrección y aceptación | Defectos y validación con la representante. | Transversal | Sistema depurado |
| 1.13.1 | Migración de datos iniciales | Limpieza y carga de productos y contactos. | Transversal | Datos verificados |
| 1.13.2 | Despliegue a producción | Servidor, dominio y SSL. | Transversal | Aplicación en producción |
| 1.14.1 | Capacitación y manual | Guías por rol y práctica. | Transversal | Manual y acta de capacitación |
| 1.15.1 | Planificación | Sprints, tareas y riesgos. | Transversal | Plan y tablero Jira |
| 1.15.2 | Seguimiento Scrum | Reuniones y control de avance. | Transversal | Actas de seguimiento |
| 1.15.3 | Validación y cierre | Revisiones con la representante y cierre. | Transversal | Actas de validación |

### 3.3 Verificación de tareas transversales

- [x] Análisis y diseño detallado (incluido en la tareas 1.1.1 y 1.1.2).
- [x] Modelo de datos y configuración del proyecto (incluido en la tareas 1.2.1 y 1.2.2).
- [x] Seguridad, roles y protección de datos personales (incluido en las tareas 1.3.2, 1.11.1 y 1.11.2).
- [x] Pruebas y corrección de errores (incluido en la tareas 1.12.1 a 1.12.4).
- [x] Migración de datos existentes (incluido en la tarea 1.13.1 para los 223 productos iniciales).
- [x] Configuración del servidor, dominio, certificados y despliegue (incluido en la tarea 1.13.2).
- [x] Capacitación de usuarios y manual (incluido en la tarea 1.14.1).
- [x] Gestión del proyecto y reuniones (incluido en la tareas 1.15.1 a 1.15.3).
- [ ] Integración con servicios externos (mensajería, pagos, facturación): no aplica. Según la sección 1.2, quedan fuera el SRI, los bancos, WhatsApp y los sistemas de proveedores.

---

## 4. Estimación de tres puntos (PERT)

### 4.1 Criterios de estimación

Los valores de esfuerzo en horas-persona parten de la ronda Delphi y de la tabla PERT del Estudio de Prefactibilidad (sección 6.4.2), con la participación del equipo de desarrollo (Scrum Master, Tester / Product Owner, Backend, Frontend, Full Stack y Diseñadora UX/UI) a partir del alcance funcional de CU-01 a CU-15, la organización de 4 cuentas previstas (1 administrador y 3 vendedores), la migración de 223 productos iniciales y las reglas operativas documentadas en la Sección 2.3:

- **Optimista (O):** Escenario favorable donde el alcance y las reglas de negocio se mantienen estables desde el inicio, no ocurren retrabajos por ambigüedades pendientes y la integración entre frontend, backend y base de datos fluye sin contratiempos.
- **Más probable (M):** Escenario base en condiciones normales de trabajo del equipo, considerando ajustes menores de interfaz, validación de reglas de negocio, pruebas ordinarias y resolución moderada de incidencias.
- **Pesimista (P):** Escenario con complicaciones razonables (sin llegar a catástrofes), tales como aclaraciones tardías de reglas pendientes (Q-06 a Q-20), ajustes en cálculos de caja/devoluciones, inconsistencias en datos iniciales o defectos de integración adicionales, cumpliéndose en todos los casos O ≤ M ≤ P.

Los paquetes del Estudio se dividieron en tareas de hasta 80 horas, conservando la suma de O, M y P de cada paquete. Los valores están pendientes de confirmación por cada integrante.

### 4.2 Tabla de estimación

E = (O + 4M + P) ÷ 6 · σ = (P − O) ÷ 6 · σ² = ((P − O) ÷ 6)². Valores en horas-persona.

| Código | Tarea | O | M | P | E | σ | σ² |
|---|---|---:|---:|---:|---:|---:|---:|
| 1.1.1 | Análisis de requisitos y reglas | 50 | 70 | 100 | 71,67 | 8,33 | 69,44 |
| 1.1.2 | Diseño UX/UI | 50 | 70 | 100 | 71,67 | 8,33 | 69,44 |
| 1.2.1 | Modelo de datos | 50 | 72 | 105 | 73,83 | 9,17 | 84,03 |
| 1.2.2 | Arquitectura y entorno base | 40 | 58 | 85 | 59,50 | 7,50 | 56,25 |
| 1.3.1 | Inicio de sesión | 36 | 52 | 76 | 53,33 | 6,67 | 44,44 |
| 1.3.2 | Usuarios, roles y permisos | 54 | 78 | 114 | 80,00 | 10,00 | 100,00 |
| 1.4.1 | Catálogo de productos | 51 | 72 | 102 | 73,50 | 8,50 | 72,25 |
| 1.4.2 | Categorías y precios | 34 | 48 | 68 | 49,00 | 5,67 | 32,11 |
| 1.4.3 | Consulta y búsqueda de stock | 51 | 72 | 102 | 73,50 | 8,50 | 72,25 |
| 1.4.4 | Alertas de stock mínimo | 34 | 48 | 68 | 49,00 | 5,67 | 32,11 |
| 1.5.1 | Registro de compras | 53 | 74 | 105 | 75,67 | 8,67 | 75,11 |
| 1.5.2 | Condición de pago y efectos | 49 | 69 | 99 | 70,67 | 8,33 | 69,44 |
| 1.5.3 | Devolución a proveedor | 48 | 67 | 96 | 68,67 | 8,00 | 64,00 |
| 1.6.1 | Registro de bajas | 33 | 48 | 69 | 49,00 | 6,00 | 36,00 |
| 1.6.2 | Inventario inicial | 44 | 64 | 92 | 65,33 | 8,00 | 64,00 |
| 1.6.3 | Ajustes de inventario | 33 | 48 | 69 | 49,00 | 6,00 | 36,00 |
| 1.7.1 | Clientes | 30 | 45 | 70 | 46,67 | 6,67 | 44,44 |
| 1.7.2 | Proveedores | 30 | 45 | 70 | 46,67 | 6,67 | 44,44 |
| 1.8.1 | Carrito y validación de stock | 52 | 72 | 100 | 73,33 | 8,00 | 64,00 |
| 1.8.2 | Pagos combinados y vuelto | 52 | 72 | 100 | 73,33 | 8,00 | 64,00 |
| 1.8.3 | Confirmación y movimientos | 52 | 72 | 100 | 73,33 | 8,00 | 64,00 |
| 1.8.4 | Comprobante y consulta de ventas | 26 | 36 | 50 | 36,67 | 4,00 | 16,00 |
| 1.8.5 | Anulación de ventas | 39 | 54 | 75 | 55,00 | 6,00 | 36,00 |
| 1.8.6 | Devolución de cliente | 39 | 54 | 75 | 55,00 | 6,00 | 36,00 |
| 1.9.1 | Gastos de caja | 38 | 55 | 80 | 56,33 | 7,00 | 49,00 |
| 1.9.2 | Jornadas de caja | 37 | 55 | 80 | 56,17 | 7,17 | 51,36 |
| 1.9.3 | Arqueo por denominaciones | 45 | 66 | 96 | 67,50 | 8,50 | 72,25 |
| 1.9.4 | Cierre y apertura automática | 30 | 44 | 64 | 45,00 | 5,67 | 32,11 |
| 1.10.1 | Consultas y filtros | 52 | 72 | 104 | 74,00 | 8,67 | 75,11 |
| 1.10.2 | Exportación a PDF y Excel | 46 | 63 | 91 | 64,83 | 7,50 | 56,25 |
| 1.10.3 | Pantalla de inicio | 32 | 45 | 65 | 46,17 | 5,50 | 30,25 |
| 1.11.1 | Seguridad y datos personales | 48 | 72 | 108 | 74,00 | 10,00 | 100,00 |
| 1.11.2 | Respaldos y restauración | 32 | 48 | 72 | 49,33 | 6,67 | 44,44 |
| 1.12.1 | Diseño de casos de prueba | 36 | 52 | 76 | 53,33 | 6,67 | 44,44 |
| 1.12.2 | Pruebas funcionales | 54 | 78 | 114 | 80,00 | 10,00 | 100,00 |
| 1.12.3 | Pruebas de integración y roles | 45 | 65 | 95 | 66,67 | 8,33 | 69,44 |
| 1.12.4 | Corrección y aceptación | 45 | 65 | 95 | 66,67 | 8,33 | 69,44 |
| 1.13.1 | Migración de datos iniciales | 20 | 35 | 55 | 35,83 | 5,83 | 34,03 |
| 1.13.2 | Despliegue a producción | 20 | 35 | 55 | 35,83 | 5,83 | 34,03 |
| 1.14.1 | Capacitación y manual | 30 | 40 | 60 | 41,67 | 5,00 | 25,00 |
| 1.15.1 | Planificación | 39 | 54 | 75 | 55,00 | 6,00 | 36,00 |
| 1.15.2 | Seguimiento Scrum | 52 | 72 | 100 | 73,33 | 8,00 | 64,00 |
| 1.15.3 | Validación y cierre | 39 | 54 | 75 | 55,00 | 6,00 | 36,00 |
| **Total** | | **1770** | **2530** | **3650** | **2590,00** | — | **2368,94** |

### 4.3 Resultado de la EDT con PERT

- E total = Σ E = 2590,00 h
- σ total = √(Σ σ²) = √2368,94 = 48,67 h
- Rango 95 % = 2590,00 ± 2 × 48,67 = de 2492,66 h a 2687,34 h

| Indicador | Valor (h) |
|---|---:|
| Esfuerzo esperado total (E total) | 2590,00 |
| Suma de varianzas (Σ σ²) | 2368,94 |
| Desviación estándar total (σ total) | 48,67 |
| Límite inferior (E total − 2 σ total) | 2492,66 |
| Límite superior (E total + 2 σ total) | 2687,34 |

### 4.4 Distribución del esfuerzo

Las funcionalidades corresponden a las fases 1.3 a 1.10; las tareas transversales, a las fases 1.1, 1.2 y 1.11 a 1.15.

| Tipo de tarea | Horas | % |
|---|---:|---:|
| Funcionalidades | 1626,67 | 62,81 |
| Tareas transversales | 963,33 | 37,19 |
| **Total** | **2590,00** | **100** |

### 4.5 Tareas de mayor incertidumbre

| Tarea | σ (h) | Causa y acción para reducirla |
|---|---:|---|
| 1.3.2 Usuarios, roles y permisos | 10,00 | **Causa:** los permisos del vendedor son contradictorios (Q-06, Q-20). **Acción:** validar la matriz de permisos con la representante antes de programar. |
| 1.11.1 Seguridad y datos personales | 10,00 | **Causa:** el equipo aún debe aprender seguridad web. **Acción:** prototipo temprano y revisión de código. |
| 1.12.2 Pruebas funcionales | 10,00 | **Causa:** dependen de la calidad de todos los módulos y de sus flujos alternos. **Acción:** preparar los casos de prueba desde el análisis y probar al cierre de cada módulo. |

---

## 5. Puntos de Caso de Uso (UCP)

### 5.1 Paso 1. Peso de los casos de uso (UUCW)

Simple (hasta 3 transacciones) = 5; medio (4 a 7) = 10; complejo (más de 7) = 15. Conteo según las especificaciones v0.3: pasos del flujo principal, más alternativas (A) y excepciones (E).

| ID | Caso de uso | Flujo principal | Flujos alternativos | Clase | Peso |
|---|---|:---:|:---:|:---:|---:|
| CU-01 | Iniciar sesión | 3 | 3 | Medio | 10 |
| CU-02 | Gestionar usuarios y permisos | 4 | 4 | Complejo | 15 |
| CU-03 | Gestionar productos | 4 | 5 | Complejo | 15 |
| CU-04 | Consultar stock | 4 | 2 | Medio | 10 |
| CU-05 | Registrar compra | 5 | 5 | Complejo | 15 |
| CU-06 | Registrar baja de inventario | 4 | 2 | Medio | 10 |
| CU-07 | Gestionar contactos | 4 | 4 | Complejo | 15 |
| CU-08 | Registrar venta | 6 | 6 | Complejo | 15 |
| CU-09 | Registrar gasto de caja | 4 | 5 | Complejo | 15 |
| CU-10 | Realizar cierre de caja | 5 | 4 | Complejo | 15 |
| CU-11 | Generar reportes | 4 | 5 | Complejo | 15 |
| CU-12 | Registrar inventario inicial y ajustes | 4 | 4 | Complejo | 15 |
| CU-13 | Registrar devolución a proveedor | 4 | 3 | Medio | 10 |
| CU-14 | Anular venta registrada | 4 | 4 | Complejo | 15 |
| CU-15 | Registrar devolución de cliente | 4 | 4 | Complejo | 15 |
| **UUCW** | | | | | **205** |

### 5.2 Paso 2. Peso de los actores (UAW)

| Actor | Clase | Peso |
|---|---|---:|
| Administrador (AC-01) | Complejo | 3 |
| Vendedor (AC-02) | Complejo | 3 |
| **UAW** | | **6** |

Cliente, Proveedor y SRI no se cuentan porque no interactúan con el sistema.

UUCP = UUCW + UAW = 205 + 6 = 211

### 5.3 Paso 3. Factor de complejidad técnica (TCF)

TCF = 0,6 + 0,01 × Σ(peso × calificación)

| Factor | Peso | Calificación | Resultado | Justificación |
|---|:---:|:---:|:---:|---|
| T1 Sistema distribuido | 2 | 3 | 6 | Aplicación web cliente y servidor. |
| T2 Objetivos de rendimiento | 1 | 3 | 3 | Venta rápida (RNF-05). |
| T3 Eficiencia para el usuario final | 1 | 5 | 5 | Uso en horas de alta afluencia. |
| T4 Procesamiento interno complejo | 1 | 2 | 2 | Caja, vuelto y pagos combinados. |
| T5 Código reutilizable | 1 | 2 | 2 | Un solo local. |
| T6 Facilidad de instalación | 0,5 | 3 | 1,5 | Acceso por navegador. |
| T7 Facilidad de uso | 0,5 | 5 | 2,5 | Personal con poca experiencia. |
| T8 Portabilidad | 2 | 4 | 8 | Teléfono y portátil (RNF-02). |
| T9 Facilidad de cambio | 1 | 3 | 3 | Permisos y reglas pendientes. |
| T10 Concurrencia | 1 | 3 | 3 | Hasta cuatro usuarios. |
| T11 Seguridad especial | 1 | 3 | 3 | Roles, caja y datos personales. |
| T12 Acceso directo de terceros | 1 | 0 | 0 | No existe. |
| T13 Capacitación especial | 1 | 2 | 2 | Capacitación práctica corta. |
| **Suma** | | | **41** | |

TCF = 0,6 + 0,01 × 41 = 1,010

### 5.4 Paso 4. Factor del entorno (ECF)

ECF = 1,4 − 0,03 × Σ(peso × calificación)

| Factor | Peso | Calificación | Resultado | Justificación |
|---|:---:|:---:|:---:|---|
| E1 Familiaridad con el proceso de desarrollo | 1,5 | 3 | 4,5 | Experiencia académica. |
| E2 Experiencia en el dominio | 0,5 | 3 | 1,5 | Cuatro entrevistas realizadas. |
| E3 Experiencia en orientación a objetos | 1 | 3 | 3 | Cursos de programación. |
| E4 Capacidad del analista líder | 0,5 | 3 | 1,5 | Intermedia. |
| E5 Motivación | 1 | 4 | 4 | Alta. |
| E6 Estabilidad de los requisitos | 2 | 2 | 4 | Preguntas pendientes (Q-06 a Q-20). |
| E7 Personal a medio tiempo | −1 | 5 | −5 | Todo el equipo estudia. |
| E8 Dificultad del lenguaje | −1 | 2 | −2 | Python ya conocido. |
| **Suma** | | | **11,5** | |

ECF = 1,4 − 0,03 × 11,5 = 1,055

### 5.5 Horas por punto

Se cuentan E1 a E6 con calificación menor a 3 (E6) y E7 a E8 con calificación mayor a 3 (E7). Hasta 2 factores: 20 h; 3 o 4: 28 h; 5 o más: 36 h.

| Concepto | Valor |
|---|---:|
| Factores E1–E6 con calificación menor a 3 | 1 |
| Factores E7–E8 con calificación mayor a 3 | 1 |
| **Total de factores desfavorables** | **2** |
| **Horas por punto** | **20** |

### 5.6 Paso 5. Resultado: puntos y esfuerzo

- UCP = 211 × 1,010 × 1,055 = 224,83 puntos
- Esfuerzo = 224,83 × 20 = 4496,60 horas-persona

| Indicador | Valor |
|---|---:|
| UUCW | 205 |
| UAW | 6 |
| UUCP | 211 |
| TCF | 1,010 |
| ECF | 1,055 |
| UCP (puntos) | 224,83 |
| Horas por punto | 20 |
| **Esfuerzo (horas-persona)** | **4496,60** |

---

## 6. Resumen de resultados

| Técnica | Horas |
|---|---:|
| EDT con PERT: esfuerzo esperado | 2590,00 |
| EDT con PERT: rango 95 % | 2492,66 a 2687,34 |
| Puntos de Caso de Uso | 4496,60 |

---

## 7. Declaración de uso de inteligencia artificial

> **Qué hacer.** Nivel autorizado: **N3**. Copilot puede usarse para revisar si la EDT omite tareas o para cuestionar las calificaciones de los factores. Los valores O, M, P y las calificaciones son decisión del equipo. Completen una fila por cada uso.

| Para qué se usó | Prompt empleado | Resultado obtenido | Análisis y aporte propio |
|---|---|---|---|
| | | | |

---

## Referencias

- Karner, G. (1993). *Resource estimation for Objectory projects*. Objective Systems SF AB.
- McConnell, S. (2006). *Software estimation: Demystifying the black art*. Microsoft Press.
- Project Management Institute. (2021). *Guía de los fundamentos para la dirección de proyectos (Guía del PMBOK)* (7.ª ed.). PMI.
- Schneider, G. y Winters, J. P. (2001). *Applying use cases: A practical guide* (2.ª ed.). Addison-Wesley.
- [Otras referencias.]

---

## Lista de verificación antes de entregar

- [ ] Todos los casos de uso del modelo aparecen en la EDT y en el conteo de transacciones, con el mismo ID.
- [ ] La EDT cumple la regla del 100 % e incluye las tareas transversales.
- [ ] Ninguna tarea supera las 80 horas en su valor más probable.
- [ ] En todas las tareas se cumple O ≤ M ≤ P.
- [ ] σ total se calculó como raíz de la suma de varianzas.
- [ ] Las transacciones de cada caso de uso coinciden con su especificación.
- [ ] Los 13 factores técnicos y los 8 del entorno tienen calificación y justificación.
- [ ] Cada fórmula muestra el reemplazo de valores.
- [ ] Se completó la declaración de uso de IA.
- [ ] Se eliminaron los bloques de instrucciones, los ejemplos y los textos entre corchetes.
