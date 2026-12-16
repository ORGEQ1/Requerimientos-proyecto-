# Estimación del Esfuerzo de Desarrollo v0.1

**EDT con PERT y Puntos de Caso de Uso**

**Pontificia Universidad Católica del Ecuador, Sede Ambato**
Escuela de Hábitat, Infraestructura y Creatividad · Carrera de Sistemas de Información

| Campo | Valor |
|---|---|
| Proyecto | [Nombre del sistema] |
| Cliente | [Nombre de la organización cliente] |
| Asignatura | Ingeniería de Requerimientos |
| Nivel y paralelo | Tercero "A" |
| Resultado de aprendizaje | RdA3 |
| Equipo | [Nombre o número del equipo] |
| Integrantes | [Integrante 1], [Integrante 2], [Integrante 3], [Integrante 4], [Integrante 5], [Integrante 6] |
| Versión | 0.1 |
| Fecha | [dd/mm/2026] |
| Docente | Ing. Alex Mora. Mg. |
| Periodo académico | 2PO2026 |

> **Cómo usar esta plantilla.** Los bloques **Qué hacer** indican la tarea de cada sección y los bloques **Ejemplo** muestran cómo se resolvió con el caso Movimiento Vital visto en clase. Bórrenlos al terminar. Todo lo que está entre corchetes `[...]` debe reemplazarse por contenido del equipo.

---

## Control de versiones

| Versión | Fecha | Autor | Descripción del cambio | Tarea Jira |
|---|---|---|---|---|
| 0.1 | [dd/mm/aaaa] | [nombre] | Primera versión de la estimación | [PROY-00] |
| | | | | |

---

## 1. Introducción

### 1.1 Propósito

Este documento estima el esfuerzo, en horas-persona, necesario para construir [nombre del sistema] mediante dos técnicas independientes: la descomposición del trabajo con estimación de tres puntos (EDT con PERT) y el método de Puntos de Caso de Uso (UCP). Sus resultados alimentan la prueba económica y la prueba de cronograma del Estudio de Prefactibilidad.

### 1.2 Alcance de la estimación

> **Qué hacer.** Indiquen qué alternativa se estima (normalmente la de desarrollo a medida), qué módulos incluye y qué queda fuera (por ejemplo, la facturación electrónica si se deja para una fase posterior). Todo lo que quede dentro del alcance debe aparecer en la EDT y en el modelo de casos de uso.

> **Ejemplo (caso Movimiento Vital).** Se estima la alternativa A, desarrollo a medida: agenda, recordatorios por WhatsApp, paquetes de sesiones, historia clínica, reportes, usuarios y roles, y dos sedes. No incluye facturación electrónica.

[Alcance.]

### 1.3 Documentos de referencia

| Documento | Versión | Ubicación en el repositorio |
|---|---|---|
| Documento de Requisitos | [v0.x] | [docs/...] |
| Modelo de casos de uso y especificaciones | [v0.x] | [docs/...] |
| Diagramas de procesos | [v0.x] | [docs/...] |
| Estudio de Prefactibilidad | [v0.x] | [docs/...] |

---

## 2. Insumos de la estimación

### 2.1 Casos de uso del sistema

> **Qué hacer.** Listen todos los casos de uso del modelo con el mismo identificador. Estos casos de uso son la base de los módulos de la EDT (sección 3) y del conteo de transacciones (sección 5).

| ID | Caso de uso | Actor principal |
|---|---|---|
| [CU-01] | | |
| [CU-02] | | |
| [CU-03] | | |

### 2.2 Actores del sistema

| Actor | Descripción y forma de interactuar con el sistema |
|---|---|
| [Actor] | |

### 2.3 Supuestos generales

> **Qué hacer.** Registren los supuestos que condicionan la estimación: tecnología prevista, tamaño y experiencia del equipo de desarrollo que construiría el sistema, nivel de calidad esperado.

1. [Supuesto.]
2. [Supuesto.]

---

## 3. Estructura de desglose del trabajo (EDT)

> **Qué hacer.** Dividan todo el trabajo del proyecto en tareas que puedan estimarse. Apliquen tres reglas:
> 1. **Regla del 100 %:** la EDT contiene todo el trabajo, no solo la programación.
> 2. **Tamaño de tarea:** entre 8 y 80 horas; una tarea mayor se divide.
> 3. **Base en los casos de uso:** agrupen los casos de uso en módulos y añadan las tareas transversales.

### 3.1 Estructura jerárquica

> **Qué hacer.** Presenten la EDT en niveles: 1 = proyecto; 2 = fases o módulos; 3 = tareas. Pueden usar una lista numerada o insertar un diagrama.

> **Ejemplo (caso Movimiento Vital).**
> 1. Sistema Movimiento Vital
>    - 1.1 Análisis y diseño
>    - 1.2 Módulo de agenda (CU-01, CU-02, CU-09)
>    - 1.3 Módulo de recordatorios (CU-03)
>    - 1.4 Módulo de paquetes (CU-04)
>    - 1.5 Módulo de pacientes e historia (CU-05, CU-06)
>    - 1.6 Reportes (CU-07)
>    - 1.7 Usuarios y seguridad (CU-08)
>    - 1.8 Pruebas · 1.9 Despliegue · 1.10 Capacitación · 1.11 Gestión

1. [Nombre del sistema]
   - 1.1 [Fase o módulo]
     - 1.1.1 [Tarea]

### 3.2 Diccionario de la EDT

> **Qué hacer.** Describan cada tarea de último nivel: qué incluye, qué casos de uso cubre y qué entregable produce. El diccionario evita que dos personas entiendan distinto la misma tarea.

| Código | Tarea | Descripción | Casos de uso | Entregable |
|---|---|---|---|---|
| [1.1.1] | | | | |
| [1.2.1] | | | | |

### 3.3 Verificación de tareas transversales

> **Qué hacer.** Marquen las tareas transversales incluidas. Si alguna no aplica, justifiquen por qué.

- [ ] Análisis y diseño detallado
- [ ] Modelo de datos y configuración del proyecto
- [ ] Seguridad, roles y protección de datos personales
- [ ] Integración con servicios externos (mensajería, pagos, facturación)
- [ ] Pruebas y corrección de errores
- [ ] Migración de datos existentes
- [ ] Configuración del servidor, dominio, certificados y despliegue
- [ ] Capacitación de usuarios y manual
- [ ] Gestión del proyecto y reuniones

---

## 4. Estimación de tres puntos (PERT)

### 4.1 Criterios de estimación

> **Qué hacer.** Expliquen cómo definieron los tres valores de cada tarea y quién participó. **Optimista (O):** todo sale bien. **Más probable (M):** condiciones normales. **Pesimista (P):** aparecen problemas razonables, no catástrofes. Debe cumplirse O ≤ M ≤ P.

[Criterios y participantes.]

### 4.2 Tabla de estimación

> **Qué hacer.** Para cada tarea calculen:
> - E = (O + 4M + P) ÷ 6
> - σ = (P − O) ÷ 6
> - σ² = ((P − O) ÷ 6)²
>
> Todos los valores en horas-persona, con dos decimales en E y σ.

> **Ejemplo (caso Movimiento Vital).** Tarea "Agenda y citas": O = 140, M = 190, P = 280. E = (140 + 4 × 190 + 280) ÷ 6 = 196,67 h; σ = (280 − 140) ÷ 6 = 23,33 h; σ² = 544,44.

| Código | Tarea | O | M | P | E | σ | σ² |
|---|---|---:|---:|---:|---:|---:|---:|
| [1.1.1] | | | | | | | |
| [1.2.1] | | | | | | | |
| [1.2.2] | | | | | | | |
| **Total** | | | | | | | |

### 4.3 Resultado de la EDT con PERT

> **Qué hacer.** La desviación total no es la suma de las desviaciones: es la raíz cuadrada de la suma de las varianzas.
> - E total = Σ E
> - σ total = √(Σ σ²)
> - Rango 95 % = E total ± 2 σ total

> **Ejemplo (caso Movimiento Vital).** 13 tareas: E total = 1.102,50 h; Σ σ² = 1.997,92; σ total = √1.997,92 = 44,70 h; rango 95 %: de 1.013 a 1.192 h.

| Indicador | Valor (h) |
|---|---:|
| Esfuerzo esperado total (E total) | |
| Suma de varianzas (Σ σ²) | |
| Desviación estándar total (σ total) | |
| Límite inferior (E total − 2 σ total) | |
| Límite superior (E total + 2 σ total) | |

### 4.4 Distribución del esfuerzo

> **Qué hacer.** Calculen qué porcentaje del esfuerzo corresponde a funcionalidades (módulos con casos de uso) y cuánto a tareas transversales. Un porcentaje de funcionalidades superior al 80 % suele indicar tareas transversales omitidas.

> **Ejemplo (caso Movimiento Vital).** Funcionalidades: 651,67 h (59 %). Tareas transversales: 450,83 h (41 %).

| Tipo de tarea | Horas | % |
|---|---:|---:|
| Funcionalidades | | |
| Tareas transversales | | |
| **Total** | | 100 |

### 4.5 Tareas de mayor incertidumbre

> **Qué hacer.** Identifiquen las tres tareas con mayor σ. Expliquen la causa de la incertidumbre y cómo podría reducirse (dividir la tarea, prueba de concepto, consulta al cliente).

| Tarea | σ (h) | Causa y acción para reducirla |
|---|---:|---|
| [Tarea] | | |

---

## 5. Puntos de Caso de Uso (UCP)

### 5.1 Paso 1. Peso de los casos de uso (UUCW)

> **Qué hacer.** Cuenten las transacciones de cada caso de uso en su especificación. Una **transacción** es un par estímulo-respuesta: el actor realiza una acción y el sistema responde. Cuenten las del flujo principal y las de los flujos alternativos. Clasificación: **simple** (hasta 3 transacciones) = 5; **medio** (4 a 7) = 10; **complejo** (más de 7) = 15.

> **Ejemplo (caso Movimiento Vital).** CU-01 Agendar cita.
> - Flujo principal: (1) busca al paciente → muestra sus datos; (2) elige fisioterapeuta y fecha → muestra horarios libres; (3) elige horario → valida cruces; (4) confirma → registra la cita y programa el recordatorio.
> - Flujos alternativos: (5) paciente nuevo → registro rápido; (6) horario ocupado → sugiere alternativas.
> - Total: 6 transacciones, clase media, peso 10. Con los 9 casos de uso del caso: UUCW = 70.

| ID | Caso de uso | Flujo principal | Flujos alternativos | Clase | Peso |
|---|---|:---:|:---:|:---:|---:|
| [CU-01] | | | | | |
| [CU-02] | | | | | |
| [CU-03] | | | | | |
| **UUCW** | | | | | |

### 5.2 Paso 2. Peso de los actores (UAW)

> **Qué hacer.** Clasifiquen cada actor. **Simple** = 1: sistema externo que se comunica mediante una API. **Medio** = 2: sistema externo que se comunica por protocolo, archivo o base de datos. **Complejo** = 3: persona que usa una interfaz gráfica.

> **Ejemplo (caso Movimiento Vital).** Recepcionista, fisioterapeuta y propietaria: complejos (3 cada uno). API de WhatsApp Business: simple (1). UAW = 10. El paciente no es actor porque no usa el sistema directamente.

| Actor | Clase | Peso |
|---|---|---:|
| [Actor] | | |
| **UAW** | | |

UUCP = UUCW + UAW = [ ] + [ ] = [ ]

### 5.3 Paso 3. Factor de complejidad técnica (TCF)

> **Qué hacer.** Califiquen cada factor de 0 (sin influencia) a 5 (influencia esencial). Resultado = peso × calificación. Cada calificación se justifica con un requisito (ID) o una característica del sistema.
>
> TCF = 0,6 + 0,01 × Σ(peso × calificación)

> **Ejemplo (caso Movimiento Vital).** T11 Seguridad especial: calificación 3, porque el sistema trata datos de salud y exige roles y consentimiento (RNF-01, RN-01). Suma de los 13 factores del caso: 28; TCF = 0,6 + 0,01 × 28 = 0,88.

| Factor | Peso | Calificación | Resultado | Justificación |
|---|:---:|:---:|:---:|---|
| T1 Sistema distribuido | 2 | | | |
| T2 Objetivos de rendimiento | 1 | | | |
| T3 Eficiencia para el usuario final | 1 | | | |
| T4 Procesamiento interno complejo | 1 | | | |
| T5 Código reutilizable | 1 | | | |
| T6 Facilidad de instalación | 0,5 | | | |
| T7 Facilidad de uso | 0,5 | | | |
| T8 Portabilidad | 2 | | | |
| T9 Facilidad de cambio | 1 | | | |
| T10 Concurrencia | 1 | | | |
| T11 Seguridad especial | 1 | | | |
| T12 Acceso directo de terceros | 1 | | | |
| T13 Capacitación especial | 1 | | | |
| **Suma** | | | | |

TCF = 0,6 + 0,01 × [ ] = [ ]

### 5.4 Paso 4. Factor del entorno (ECF)

> **Qué hacer.** Califiquen de 0 a 5 los factores del equipo que construiría el sistema. Sean realistas: sobrevalorar al equipo reduce artificialmente el resultado. E7 y E8 tienen peso negativo.
>
> ECF = 1,4 − 0,03 × Σ(peso × calificación)

> **Ejemplo (caso Movimiento Vital).** E2 Experiencia en el dominio: calificación 2, porque es el primer sistema del equipo en el área de salud. Suma de los 8 factores del caso: 18; ECF = 1,4 − 0,03 × 18 = 0,86.

| Factor | Peso | Calificación | Resultado | Justificación |
|---|:---:|:---:|:---:|---|
| E1 Familiaridad con el proceso de desarrollo | 1,5 | | | |
| E2 Experiencia en el dominio | 0,5 | | | |
| E3 Experiencia en orientación a objetos | 1 | | | |
| E4 Capacidad del analista líder | 0,5 | | | |
| E5 Motivación | 1 | | | |
| E6 Estabilidad de los requisitos | 2 | | | |
| E7 Personal a medio tiempo | −1 | | | |
| E8 Dificultad del lenguaje | −1 | | | |
| **Suma** | | | | |

ECF = 1,4 − 0,03 × [ ] = [ ]

### 5.5 Horas por punto

> **Qué hacer.** Regla de Schneider y Winters: cuenten los factores E1 a E6 con calificación **menor a 3** y los factores E7 y E8 con calificación **mayor a 3**. Hasta 2 factores: 20 h por punto; 3 o 4: 28 h; 5 o más: 36 h.

> **Ejemplo (caso Movimiento Vital).** Solo E2 tiene calificación menor a 3; E7 y E8 no superan 3. Factores desfavorables: 1 → 20 h por punto.

| Concepto | Valor |
|---|---:|
| Factores E1–E6 con calificación menor a 3 | |
| Factores E7–E8 con calificación mayor a 3 | |
| **Total de factores desfavorables** | |
| **Horas por punto** | |

### 5.6 Paso 5. Resultado: puntos y esfuerzo

> **Qué hacer.** Calculen los puntos de caso de uso ajustados y el esfuerzo. Muestren el reemplazo de valores en cada fórmula.
> - UCP = UUCP × TCF × ECF
> - Esfuerzo = UCP × horas por punto

> **Ejemplo (caso Movimiento Vital).** UCP = 80 × 0,88 × 0,86 = 60,54 puntos. Esfuerzo = 60,54 × 20 = 1.210,88 h.

- UCP = [UUCP] × [TCF] × [ECF] = [ ] puntos
- Esfuerzo = [UCP] × [h] = [ ] horas-persona

| Indicador | Valor |
|---|---:|
| UUCW | |
| UAW | |
| UUCP | |
| TCF | |
| ECF | |
| UCP (puntos) | |
| Horas por punto | |
| **Esfuerzo (horas-persona)** | |

---

## 6. Resumen de resultados

> **Qué hacer.** Presenten los resultados de ambas técnicas. El contraste entre ellas, la duración y el precio se desarrollarán en la siguiente etapa del Estudio de Prefactibilidad.

| Técnica | Horas |
|---|---:|
| EDT con PERT: esfuerzo esperado | |
| EDT con PERT: rango 95 % | [... a ...] |
| Puntos de Caso de Uso | |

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
