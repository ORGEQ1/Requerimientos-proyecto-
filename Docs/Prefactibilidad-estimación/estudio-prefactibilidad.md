# Estudio de Prefactibilidad v0.1

**Pontificia Universidad Católica del Ecuador, Sede Ambato**
Escuela de Hábitat, Infraestructura y Creatividad · Carrera de Sistemas de Información

| Campo | Valor |
|---|---|
| Proyecto | [Nombre del sistema] |
| Cliente | [Nombre de la organización cliente] |
| Asignatura | Ingeniería de Requerimientos |
| Nivel y paralelo | Tercero "A" |
| Resultado de aprendizaje | RdA3 – Criterio 1 |
| Equipo | [Nombre o número del equipo] |
| Integrantes | [Integrante 1], [Integrante 2], [Integrante 3], [Integrante 4], [Integrante 5], [Integrante 6] |
| Versión | 0.1 |
| Fecha | [dd/mm/2026] |
| Docente | Ing. Alex Mora. Mg. |
| Periodo académico | 2PO2026 |

> **Cómo usar esta plantilla.** Los bloques que empiezan con **Qué recopilar** indican la información que deben reunir; bórrenlos al terminar. Todo lo que está entre corchetes `[...]` debe reemplazarse por contenido del equipo.

---

## Control de versiones

> **Qué recopilar.** Registren cada versión que se suba al repositorio. Usen el mismo número de versión del commit o de la etiqueta en GitHub y el código de la tarea de Jira.

| Versión | Fecha | Autor | Descripción del cambio | Tarea Jira |
|---|---|---|---|---|
| 0.1 | [dd/mm/aaaa] | [nombre] | Primera versión del estudio | [PROY-00] |
| | | | | |

---

## 1. Resumen ejecutivo

> **Qué recopilar.** Escríbanlo al final, en una sola página, para quien decide y paga. Debe contener: (1) el problema con una cifra que lo dimensione; (2) las alternativas evaluadas en una frase; (3) la alternativa recomendada; (4) su inversión, costo anual, beneficio anual, período de recuperación y VAN; (5) el plazo y las fases; (6) la decisión concreta que se solicita.
>
> *Ejemplo del caso Movimiento Vital:* "El centro pierde cerca del 15 % de sus citas por inasistencia [...] Recomendamos el desarrollo a medida, con una inversión de $15.312 [...] Decisión solicitada: aprobar la fase 1."

[Redacten aquí el resumen ejecutivo, entre 250 y 400 palabras.]

---

## 2. Introducción

### 2.1 Propósito del estudio

> **Qué recopilar.** Expliquen qué decisión debe apoyar este estudio y para quién se escribe (patrocinador, propietario, gerencia).

[Propósito.]

### 2.2 Alcance del estudio

> **Qué recopilar.** Indiquen qué procesos y áreas del cliente cubre el estudio y cuáles quedan fuera. Aclaren que es un estudio de **prefactibilidad**: compara alternativas con estimaciones razonadas y supuestos escritos, no con cotizaciones firmes.

[Alcance.]

### 2.3 Documentos de referencia

> **Qué recopilar.** Listen los documentos previos del proyecto en los que se basa el estudio, con su versión y su ubicación en el repositorio.

| Documento | Versión | Ubicación en el repositorio |
|---|---|---|
| Project Charter | [v0.x] | [docs/...] |
| Documento de Elicitación | [v0.x] | [docs/...] |
| Documento de Requisitos | [v0.x] | [docs/...] |
| Modelo de casos de uso | [v0.x] | [docs/...] |
| Diagramas de procesos | [v0.x] | [docs/...] |

### 2.4 Normas y estándares aplicados

> **Qué recopilar.** Citen las normas que respaldan el estudio y digan para qué usan cada una. Mínimo: ISO/IEC/IEEE 29148:2018 (característica *factible* de los requisitos), ISO/IEC/IEEE 15288 (análisis del negocio y evaluación de alternativas de solución) y, si el sistema trata datos de personas, la Ley Orgánica de Protección de Datos Personales (LOPDP) y su Reglamento General. Agreguen la normativa propia del sector del cliente.

| Norma | Uso en este estudio |
|---|---|
| ISO/IEC/IEEE 29148:2018 | [...] |
| ISO/IEC/IEEE 15288 | [...] |
| LOPDP (2021) y Reglamento (2023) | [...] |
| [Normativa del sector] | [...] |

---

## 3. Diagnóstico de la situación actual

### 3.1 Descripción del sistema actual

> **Qué recopilar.** Describan cómo trabaja hoy el cliente: qué procesos realiza, con qué herramientas (papel, hojas de cálculo, sistemas), quiénes intervienen y qué problemas se observaron en la elicitación. Usen la información del Documento de Requisitos y de los diagramas de procesos.

[Descripción.]

### 3.2 Datos del negocio

> **Qué recopilar.** Reúnan las cifras que usarán en las pruebas económica y de cronograma. Cada cifra debe tener una fuente: entrevista (a quién y en qué fecha), documento del cliente, observación o referencia de mercado. Si una cifra es estimada, díganlo.

| Indicador | Valor | Unidad | Fuente |
|---|---|---|---|
| [Ej.: transacciones, citas o pedidos por día] | | | |
| [Ej.: precio o valor promedio] | | | |
| [Ej.: tasa de errores, pérdidas o inasistencias] | | | |
| [Ej.: horas dedicadas a tareas manuales] | | | |
| [Ej.: costo por hora del personal] | | | |
| [Ej.: días laborables al año] | | | |
| [Ej.: fecha límite del cliente] | | | |

### 3.3 Análisis PIECES

> **Qué recopilar.** Clasifiquen los problemas del sistema actual en las seis categorías de PIECES. Cada problema necesita una evidencia y debe vincularse con los requisitos que lo atienden. Si una categoría no presenta problemas, escríbanlo.

| Categoría | Problema observado | Evidencia | Requisitos |
|---|---|---|---|
| Rendimiento | [...] | [...] | [RF-xx] |
| Información | [...] | [...] | |
| Economía | [...] | [...] | |
| Control y seguridad | [...] | [...] | |
| Eficiencia | [...] | [...] | |
| Servicio | [...] | [...] | |

---

## 4. Requisitos clave para la evaluación

> **Qué recopilar.** Seleccionen del Documento de Requisitos entre 8 y 15 requisitos que realmente diferencian a las alternativas (funcionales, no funcionales y reglas de negocio). Asignen a cada uno una prioridad:
> - **Eliminatorio:** si una alternativa no lo cumple, se descarta.
> - **Obligatorio:** debe cumplirse, pero admite soluciones parciales o por fases.
> - **Deseable.**
>
> Conserven los mismos ID del Documento de Requisitos para mantener la trazabilidad e indiquen quién lo pidió.

| ID | Requisito | Tipo | Prioridad | Fuente |
|---|---|---|---|---|
| [RF-01] | [...] | Funcional | [Eliminatorio] | [stakeholder] |
| [RF-02] | | | | |
| [RNF-01] | | No funcional | | |
| [RN-01] | | Regla de negocio | | |

---

## 5. Soluciones candidatas

### 5.1 Descripción de las alternativas

> **Qué recopilar.** Planteen al menos **tres** alternativas reales y de naturaleza distinta, por ejemplo: (A) desarrollo a medida, (B) software comercial o como servicio (SaaS), (C) mejorar lo que el cliente ya tiene. Para el software comercial, investiguen un producto concreto y citen su página o su lista de precios con la fecha de consulta. Eviten alternativas de relleno.

**Alternativa A: [nombre].** [Descripción en un párrafo.]

**Alternativa B: [nombre].** [Descripción en un párrafo.]

**Alternativa C: [nombre].** [Descripción en un párrafo.]

### 5.2 Matriz de sistemas candidatos

> **Qué recopilar.** Comparen las alternativas en las mismas características. Agreguen una fila por cada requisito eliminatorio para mostrar si lo cumple.

| Característica | A | B | C |
|---|---|---|---|
| Qué se automatiza | | | |
| Tecnología o producto | | | |
| Dónde quedan los datos | | | |
| [Requisito eliminatorio] | | | |
| Inversión inicial (USD) | | | |
| Costo anual (USD) | | | |
| Tiempo de implantación | | | |
| Soporte y mantenimiento | | | |

---

## 6. Pruebas de factibilidad

> **Qué recopilar.** Evalúen cada alternativa con las cinco pruebas. Escala: **5** excelente, sin riesgos; **4** buena, riesgos menores; **3** aceptable con condiciones; **2** débil; **1** no aceptable. **Todo puntaje lleva una justificación** que cite requisitos (ID), cifras o evidencias. La prueba técnica es la central del criterio de evaluación: desarróllenla con más profundidad.

### 6.1 Factibilidad operativa

> **Qué recopilar.** Respondan para cada alternativa: ¿qué problemas del análisis PIECES resuelve y cuáles no?; ¿los usuarios la aceptarán? (recojan la opinión de quienes la usarán todos los días, no solo del patrocinador); ¿quién podría resistirse al cambio y por qué?; ¿cuánta capacitación requiere?

#### 6.1.1 Problemas PIECES que resuelve cada alternativa

| Categoría | A | B | C |
|---|---|---|---|
| Rendimiento | | | |
| Información | | | |
| Economía | | | |
| Control y seguridad | | | |
| Eficiencia | | | |
| Servicio | | | |

#### 6.1.2 Aceptación, resistencia al cambio y capacitación

[Análisis.]

#### 6.1.3 Resultado

| Alternativa | Puntaje (1–5) | Justificación |
|---|---|---|
| A | | |
| B | | |
| C | | |

### 6.2 Factibilidad técnica

> **Qué recopilar.** Esta sección es la base de la calificación del RdA3, Criterio 1. Debe considerar todas las variables técnicas relevantes, con evidencia.

#### 6.2.1 Infraestructura actual del cliente

> **Qué recopilar.** Inventario real: equipos (cantidad, sistema operativo, capacidad), conectividad (tipo y velocidad), servidores o hosting existentes, dispositivos móviles, sistemas que ya usa.

| Recurso | Descripción | Cantidad |
|---|---|---|
| [Computadoras] | | |
| [Conectividad] | | |
| [Servidores o hosting] | | |
| [Sistemas existentes] | | |

#### 6.2.2 Perfil técnico del equipo de desarrollo

> **Qué recopilar.** Tecnologías que el equipo domina, tecnologías que tendría que aprender y experiencia previa en proyectos similares. Sean honestos: es una variable de riesgo.

[Perfil.]

#### 6.2.3 Evaluación por dimensión técnica

> **Qué recopilar.** Evalúen cada dimensión para cada alternativa con una frase y un nivel de riesgo (bajo, medio o alto).

| Dimensión | A | B | C |
|---|---|---|---|
| Madurez tecnológica | | | |
| Experiencia del equipo | | | |
| Infraestructura necesaria | | | |
| Integración con otros sistemas | | | |
| Seguridad (roles, cifrado, respaldos) | | | |
| Escalabilidad y rendimiento | | | |
| Soporte y mantenimiento | | | |

#### 6.2.4 Riesgos técnicos y prueba de concepto

> **Qué recopilar.** Identifiquen los dos o tres riesgos técnicos más importantes y cómo se reducirían. Si es posible, describan una prueba de concepto pequeña que convierta una suposición en evidencia (por ejemplo, conectarse a una API o desplegar un "Hola mundo" en el hosting propuesto).

[Riesgos y prueba de concepto.]

#### 6.2.5 Resultado

| Alternativa | Puntaje (1–5) | Justificación |
|---|---|---|
| A | | |
| B | | |
| C | | |

### 6.3 Factibilidad de cronograma

> **Qué recopilar.** Indiquen la fecha límite del cliente y si es **obligatoria** (ley, contrato, apertura, temporada) o **deseable**. Estimen en semanas cada fase para cada alternativa y calculen la holgura. Si una alternativa no alcanza, propongan una entrega por fases.

Fecha límite: [fecha] · Tipo: [obligatoria / deseable] · Motivo: [...]

| Fase (semanas) | A | B | C |
|---|---|---|---|
| Análisis y diseño o configuración | | | |
| Construcción o adaptación | | | |
| Pruebas | | | |
| Migración y capacitación | | | |
| **Total** | | | |
| **Holgura frente a la fecha límite** | | | |

| Alternativa | Puntaje (1–5) | Justificación |
|---|---|---|
| A | | |
| B | | |
| C | | |

### 6.4 Factibilidad económica

#### 6.4.1 Supuestos

> **Qué recopilar.** Escriban cada supuesto con su fuente: tarifa por hora de desarrollo, precios de hosting o suscripción (con fecha de consulta), tasa de descuento y horizonte de evaluación (sugerido: 10 % y 5 años). Usen dólares de Estados Unidos.

1. [Supuesto y fuente.]
2. [Supuesto y fuente.]

#### 6.4.2 Estimación del esfuerzo y del costo de desarrollo

> **Qué recopilar.** Estimen el desarrollo de la alternativa que implica construir software (normalmente la A) con dos técnicas independientes: EDT con PERT y Puntos de Caso de Uso. Usen los casos de uso de su modelo con los mismos identificadores. Presenten el resultado como rango, no como una cifra única. Si las dos técnicas difieren más de 30 %, revisen los supuestos antes de continuar.

**a) Ronda Delphi del equipo.** Estimación individual en horas, antes de aplicar las técnicas.

| Integrante | Ronda 1 (h) | Ronda 2 (h) |
|---|---:|---:|
| [Integrante 1] | | |
| [Integrante 2] | | |
| **Mediana** | | |

Supuestos que explicaron las diferencias: [...]

**b) EDT con PERT.** Incluyan todo el trabajo: módulos funcionales y tareas transversales (análisis, base de datos, seguridad y protección de datos, pruebas, migración y despliegue, capacitación, gestión). Tareas de 8 a 80 horas cuando sea posible. E = (O + 4M + P) ÷ 6; σ = (P − O) ÷ 6; σ total = √(Σ σ²).

| Tarea | O | M | P | E | σ |
|---|---:|---:|---:|---:|---:|
| [Análisis y diseño detallado] | | | | | |
| [Módulo (CU-xx, CU-yy)] | | | | | |
| [Pruebas] | | | | | |
| [Migración y despliegue] | | | | | |
| [Capacitación] | | | | | |
| [Gestión del proyecto] | | | | | |
| **Total** | | | | | |

Rango con 95 % de confianza (E total ± 2 σ total): [... a ... horas]

**c) Puntos de Caso de Uso.** Clasificación por transacciones: simple (≤ 3) = 5; medio (4 a 7) = 10; complejo (> 7) = 15.

| ID | Caso de uso | N.º de transacciones | Clase | Peso |
|---|---|:---:|:---:|:---:|
| [CU-01] | | | | |
| [CU-02] | | | | |
| **UUCW** | | | | |

Actores: sistema con API = 1; protocolo o archivo = 2; persona con interfaz gráfica = 3.

| Actor | Tipo | Peso |
|---|---|:---:|
| [Actor] | | |
| **UAW** | | |

Factores de complejidad técnica: califiquen de 0 (no influye) a 5 (esencial) y justifiquen.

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
| **Suma (TFactor)** | | | | |

Factores del entorno: califiquen de 0 a 5 y justifiquen con honestidad.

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
| **Suma (EFactor)** | | | | |

- TCF = 0,6 + 0,01 × TFactor = [...]
- ECF = 1,4 − 0,03 × EFactor = [...]
- UCP = (UUCW + UAW) × TCF × ECF = [...]
- Esfuerzo = UCP × horas por punto = [...]

Horas por punto (Schneider y Winters): cuenten E1–E6 con calificación menor a 3 y E7–E8 con calificación mayor a 3. Hasta 2: 20 h; 3 o 4: 28 h; 5 o más: 36 h. Factores desfavorables: [n] → [h] horas por punto.

**d) Contraste y estimación adoptada.**

| Concepto | Horas |
|---|---:|
| EDT con PERT (esperado) | |
| Puntos de Caso de Uso | |
| Diferencia (%) | |
| **Estimación adoptada (más probable)** | |
| Optimista | |
| Pesimista | |

Criterio de conciliación aplicado: [diferencia hasta 15 %: conciliar; 15 a 30 %: revisar supuestos; más de 30 %: no decidir todavía.]

**e) Duración.** Duración = esfuerzo ÷ (personas × horas productivas por semana × eficiencia). Personas: [n]; horas productivas: [h]; eficiencia: [%]; duración: [semanas]. Compárenla con la fecha límite de la sección 6.3.

**f) Costo y precio.**

| Concepto | Optimista | Más probable | Pesimista |
|---|---:|---:|---:|
| Horas | | | |
| Tarifa por hora (USD) | | | |
| Costo base (horas × tarifa + costos directos) | | | |
| Contingencia ([%]) | | | |
| Margen ([%]) | | | |
| **Precio (USD)** | | | |

Fuente de la tarifa por hora, con fecha de consulta: [...]. El precio más probable es el valor que se lleva a la tabla de costos de desarrollo.

#### 6.4.3 Costos de desarrollo (inversión, una sola vez)

| Concepto | A | B | C |
|---|---:|---:|---:|
| Análisis, diseño y programación o configuración | | | |
| Equipos o licencias | | | |
| Migración de datos | | | |
| Capacitación inicial | | | |
| **Total inversión** | | | |

#### 6.4.4 Costos de operación (cada año)

| Concepto | A | B | C |
|---|---:|---:|---:|
| Hosting, suscripciones o servicios en la nube | | | |
| Servicios de terceros (mensajes, pagos, APIs) | | | |
| Mantenimiento y soporte | | | |
| **Total operación anual** | | | |

#### 6.4.5 Beneficios tangibles (cada año)

> **Qué recopilar.** Cada beneficio con su fórmula y los datos de la sección 3.2. Ejemplo: inasistencias recuperadas = citas por día × (tasa actual − tasa esperada) × precio × días al año. Sean conservadores y expliquen por qué cada alternativa logra un efecto distinto.

| Beneficio | Fórmula | A | B | C |
|---|---|---:|---:|---:|
| [Aumento de ingresos] | | | | |
| [Reducción de horas de trabajo] | | | | |
| [Reducción de otros costos] | | | | |
| **Total beneficio anual** | | | | |

#### 6.4.6 Beneficios intangibles

> **Qué recopilar.** Descríbanlos sin asignarles cifras: satisfacción de clientes, imagen, mejores decisiones, menos errores, mejor clima laboral.

[Beneficios intangibles.]

#### 6.4.7 Indicadores

> **Qué recopilar.** Calculen con las fórmulas siguientes y muestren el procedimiento en el Anexo A.

- Beneficio neto anual = beneficio anual − costo de operación anual
- Período de recuperación = inversión ÷ beneficio neto anual
- ROI = (beneficios totales − costos totales) ÷ costos totales × 100
- VAN = − inversión + Σ beneficio neto(t) ÷ (1 + i)^t, para t = 1 … n

| Indicador | A | B | C |
|---|---:|---:|---:|
| Beneficio neto anual (USD) | | | |
| Período de recuperación (meses) | | | |
| ROI a [n] años (%) | | | |
| VAN al [i] % (USD) | | | |
| **Puntaje económico (1–5)** | | | |

### 6.5 Factibilidad legal

> **Qué recopilar.** Identifiquen las normas que aplican y los riesgos de cada alternativa. No se requiere una interpretación jurídica, sino identificar obligaciones y riesgos; verifiquen siempre en la fuente oficial vigente.

#### 6.5.1 Datos personales

> **Qué recopilar.** ¿Qué datos personales trata el sistema? ¿Hay datos sensibles (salud, por ejemplo)? ¿Dónde se almacenarán en cada alternativa (país y proveedor)? ¿Cómo se obtendrá el consentimiento? ¿Hay transferencia internacional? ¿Qué medidas de seguridad se aplicarán?

[Análisis.]

#### 6.5.2 Licencias, contratos y propiedad

> **Qué recopilar.** Licencias de cada componente o producto y si permiten el uso previsto; contrato con el proveedor (SLA, exportación de datos al terminar); propiedad del código fuente y de los datos.

[Análisis.]

#### 6.5.3 Normativa del sector

[Normas propias del sector del cliente: salud, tributaria, financiera, educativa, etc.]

#### 6.5.4 Resultado

| Alternativa | Puntaje (1–5) | Justificación |
|---|---|---|
| A | | |
| B | | |
| C | | |

---

## 7. Matriz de análisis de factibilidad

### 7.1 Pesos de cada prueba

> **Qué recopilar.** Fijen los pesos **antes** de calificar y justifíquenlos según lo que más importa al cliente. Deben sumar 100 %. Sugerencia de partida: técnica 30 %, operativa 25 %, económica 20 %, cronograma 15 %, legal 10 %.

[Justificación de los pesos.]

### 7.2 Filtro de requisitos eliminatorios

| Requisito eliminatorio | A | B | C |
|---|:---:|:---:|:---:|
| [ID y descripción] | [Sí/No] | | |

### 7.3 Matriz ponderada

> **Qué recopilar.** Puntaje ponderado de cada alternativa = Σ (peso × puntaje). Las alternativas que no superan el filtro se marcan como descartadas.

| Prueba | Peso | A | B | C |
|---|:---:|:---:|:---:|:---:|
| Operativa | | | | |
| Técnica | | | | |
| Económica | | | | |
| Cronograma | | | | |
| Legal | | | | |
| **Total ponderado (sobre 5)** | 100 % | | | |
| **Supera el filtro de eliminatorios** | | | | |

### 7.4 Análisis de sensibilidad

> **Qué recopilar.** Si la diferencia entre las dos mejores alternativas es menor a 0,3 puntos, prueben otra distribución de pesos razonable y digan si la recomendación cambia.

[Análisis de sensibilidad.]

---

## 8. Propuesta del sistema

### 8.1 Alternativa recomendada

> **Qué recopilar.** Nombren la alternativa y expliquen en un párrafo por qué, citando los resultados de las pruebas. Expliquen también por qué se descartaron las otras.

[Recomendación.]

### 8.2 Condiciones para el éxito

[Qué tiene que ocurrir para que la alternativa funcione: cláusulas del contrato, capacitación, disponibilidad del personal, etc.]

### 8.3 Plan de implementación por fases

| Fase | Entregables y requisitos que cubre | Semana de inicio | Semana de fin |
|---|---|---|---|
| 1 | | | |
| 2 | | | |

### 8.4 Riesgos y mitigación

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| [...] | [baja/media/alta] | [bajo/medio/alto] | [...] |

### 8.5 Decisión solicitada

[Qué se pide aprobar, con qué presupuesto y para cuándo.]

---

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
