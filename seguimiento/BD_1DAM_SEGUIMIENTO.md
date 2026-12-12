# Seguimiento técnico — Bases de Datos (1.º DAM)

> **Uso**: registro objetivo de resultados académicos de los casos prácticos para seguimiento familiar.  
> **Transparencia**: el repositorio es público. Se registrarán aciertos, errores, omisiones, justificaciones incorrectas, grado de autonomía y progresos con evidencia concreta, **sin maquillar el rendimiento** ni atribuir capacidades no demostradas. No se incluirán datos ajenos a la evaluación académica.

## Estado al 12 de diciembre de 2026

- Programa: comprensión de enunciados empresariales y extracción de requisitos para modelo E/R (Chen).
- Referencias de nivel: UD2 de diseño conceptual y enunciados empresariales tipo examen proporcionados.
- Bloque de prácticas: casos 01–03 (tres documentos Word editables, sin diagramas).
  - Caso 01: empresa de mantenimiento de climatización — avisos, técnicos y actuaciones.
  - Caso 02: distribuidora alimentaria — pedidos, proveedores, inventarios.
  - Caso 03: centro de formación para empresas — cursos, ediciones, inscripciones y certificados.
  - La planificación preveía 6 preguntas de comprensión y 8 técnicas por caso. El PDF entregado del caso 01 contiene 5 preguntas A y 8 B (13 en total); los casos 02 y 03 quedan por verificar.
- **Entregas recibidas de estos tres casos: 1/3.**
- **Casos corregidos: 1/3 (primera entrega).**
- **Rendimiento observado:** caso 01 con aciertos básicos y omisiones de relaciones, mínimos y justificación. Refuerzo focalizado posterior: cardinalidades mínimas y máximas correctas en dos casos breves, distinción ED/ID correcta, con omisión de la conclusión y clave compuesta en la primera pregunta. Pendiente comprobar transferencia a enunciados extensos.

## Criterios de corrección (observación basada en respuestas)

Se evaluará cada apartado en escala **0–3**:
- 0: omitido o no se comprende el requisito.
- 1: identificación parcial, contradicciones o ayuda intensa.
- 2: esencialmente correcto con omisiones o justificación incompleta.
- 3: correcto, justificable con el enunciado y autónomo.

**Dimensiones**:
1. Comprensión literal: quién actúa, qué hace, para qué y en qué orden.
2. Comprensión inferencial acotada: consecuencias y restricciones explícitamente derivables.
3. Expresión escrita: frases completas, claridad, coherencia, no respuestas vacías.
4. Entidades frente a atributos: separación argumentada.
5. Relaciones y roles: distinción entre vínculos, con verbos precisos.
6. Cardinalidades máximas: 1:1, 1:N, N:M justificadas en ambos sentidos.
7. Participación mínima: 0/1 y máximos cuando el texto permita afirmarlos.
8. Entidades débiles: dependencia de identificación, clave local y entidad propietaria.
9. Fidelidad al texto: no inventa condiciones no especificadas.
10. Autonomía: sin ayuda, con pistas o con explicación completa.

## Bitácora

| Fecha de entrega | Caso | Comprensión literal (0–3) | Expresión (0–3) | Entidades/atributos (0–3) | Relaciones (0–3) | Cardinalidades (0–3) | Entidades débiles (0–3) | Autonomía | Estado |
|---|---|---|---|---|---|---|---|---|
| 2026-12-12 | 01 — Mantenimiento técnico | 2 | 1 | 2 | 1 | 2 | 0 | No verificable | Corregido; revisión recomendada |
| Pendiente | 02 — Distribución alimentaria | — | — | — | — | — | — | — | No entregado |
| Pendiente | 03 — Academia profesional | — | — | — | — | — | — | — | No entregado |

**Regla de rigor**: no se actualizará una puntuación sin leer el archivo de respuestas correspondiente. No se comunicarán conclusiones de capacidad general, diagnósticos, ni pronósticos categóricos a partir de pocas prácticas.

## Próxima actuación
Completar la respuesta 1 del refuerzo y comprobar la transferencia de los conceptos en el caso 02; revisar las omisiones de relaciones y restricciones del caso 01. Recibir los casos 02 y 03. Mantener la fase de comprensión; no comenzar diagramas Chen sin autorización.

## Política de evaluación acordada

- **Comunicación al alumno:** tono respetuoso, corrección individual, refuerzo de aciertos reales, pistas concretas para que detecte sus errores y nuevas actividades adaptadas.
- **Registro en este `.md`:** evaluación estrictamente factual y completa; anotar lo que resolvió correctamente, lo que omitió y por qué cada respuesta falla, aunque el rendimiento sea bajo. No inflar notas ni conclusiones para resultar amable.
- **Sin resultados ficticios:** hasta que se reciban los documentos respondidos no hay puntuaciones ni diagnósticos. La falta de una entrega no equivale a suspenso.

## Caso 01 — Primera corrección (12/12/2026)

Fuente: PDF cumplimentado del caso de climatización, 4 páginas. 12/13 contestadas; 2 completas (A5, B5), 10 parciales o incompletas y 1 omitida (B7). No es una nota oficial. No se penaliza ortografía separadamente; se observa que los errores de escritura y las listas sin explicación reducen claridad. La autonomía fuera de la conversación no es verificable.

| Pregunta | Valoración | Evidencia y omisiones |
|---|---|---|
| A1 | Parcial | Actividad y objetivo genérico correctos; faltan prevención, ubicación, antecedentes y trabajos concretos. |
| A2 | Parcial | Asignación y datos de actuación correctos; omite apertura y datos del aviso. |
| A3 | Parcial | Distingue cliente, local y equipo; falta ejemplo de cadena solicitado. |
| A4 | Parcial | Distingue asignado y ejecutor; faltan coordinación, contacto y explicación de independencia de roles. |
| A5 | Completa | Cliente sin locales y aviso sin visita/actuaciones; conviene precisar actuaciones registradas. |
| B1 | Parcial | Identifica las seis entidades; no define ni justifica ninguna con el texto. |
| B2 | Parcial | Cinco atributos asignados correctamente; no explica por qué son atributos. |
| B3 | Parcial | Tres de seis vínculos principales; faltan técnico-aviso, aviso-actuación, técnico-actuación y verbos en ambos sentidos. |
| B4 | Parcial | Dos máximas 1:N correctas y explicadas; omite posibilidad de cero locales y cero equipos. |
| B5 | Completa | 1:N, cero avisos posibles, un equipo por aviso. |
| B6 | Parcial | Técnico responsable-aviso 1:N correcto; omite mínimo cero del técnico y relación técnico-actuación. |
| B7 | Omitida | No hay respuesta; no se demuestra comprensión de clave local, dependencia de existencia ni de identificación. |
| B8 | Parcial | Enumera temas relevantes y menciona conservación de avisos; no desarrolla seis restricciones verificables. |

**Prioridades:** responder todos los verbos de cada pregunta (identificar, explicar, justificar, ejemplificar); expresar mínimos y máximos en ambos sentidos; localizar los seis vínculos; diferenciar dependencia de existencia e identificación; redactar reglas completas. La inferencia sobre participación mínima aparece correctamente en A5 y B5, pero no se aplica sistemáticamente. No se observan contradicciones materiales explícitas con el enunciado; predominan omisiones. No se puede afirmar progreso longitudinal hasta comparar otra entrega. Se recomienda revisar B3, B6, B7 y B8 antes del siguiente caso, sin crear nuevos ejercicios ni dibujar Chen.

## Refuerzo focalizado — Dependencias y cardinalidades (12/12/2026)

Fuente: PDF cumplimentado de refuerzo, 3 páginas, 4 preguntas. Todas contestadas; 3 completas y 1 parcial. Escala por pregunta 0–3, con igual peso: 11/12 (9,2/10 orientativo, no nota oficial). Los ejemplos resueltos estaban disponibles en el propio documento; la autonomía no es verificable y el ejercicio es más breve y guiado que el caso empresarial 01. No modifica retrospectivamente su evaluación ni el contador 1/3 de casos principales.

| Pregunta | Puntos | Evidencia |
|---|---:|---|
| 1 — Factura/línea, ED e ID | 2/3 | Reconoce y justifica ambas dependencias. Omite declarar LÍNEA débil y explicitar la combinación identificador de factura + número de línea. |
| 2 — Línea con código propio | 3/3 | ED permanece, ID desaparece, entidad fuerte; justifica los tres correctamente. |
| 3 — Departamento/empleado | 3/3 | Pares (0,N) y (1,1), relación 1:N y justificaciones correctas. |
| 4 — Curso/estudiante | 3/3 | Pares (1,N) y (0,N), relación N:M y justificaciones correctas; redacción final mejorable. |

**Comparación con caso 01:** en B7 no había respuesta sobre identificación dependiente; aquí distingue ED e ID y explica la variante con identificador propio, pero aún omite la clave compuesta explícita en P1. En B4 omitía mínimos; aquí los cuatro mínimos y cuatro máximos de P3/P4 son correctos, junto con las dos cardinalidades generales. Mejora observada en ejercicios breves con apoyo de ejemplos; no permite afirmar dominio en casos extensos ni autonomía. Persiste la necesidad de responder todas las partes de la pregunta y revisar la redacción. No se han reevaluado la extracción global de relaciones ni las restricciones empresariales. Próximo paso: completar P1 y continuar con caso 02, sin diagramas ni nuevos ejercicios.
