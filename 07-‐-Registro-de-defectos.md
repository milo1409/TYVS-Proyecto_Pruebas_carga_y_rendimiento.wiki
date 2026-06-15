# Registro de defectos de rendimiento

## Objetivo

Esta sección documenta los defectos de rendimiento y comportamiento funcional identificados durante la ejecución de las pruebas con k6.

El registro de defectos permite relacionar los resultados observados con su impacto, causa probable y propuesta de mejora. Esto facilita el seguimiento técnico y la toma de decisiones para futuras correcciones.

## Resumen de defectos identificados

| Identificador | Escenario             | Descripción                                                            | Severidad | Prioridad |
| ------------- | --------------------- | ---------------------------------------------------------------------- | --------- | --------- |
| PERF-001      | Ejecuciones iniciales | Respuestas `DUPLICATED` por reutilización de identificadores           | Media     | Alta      |
| PERF-002      | Soak Test             | Configuración inicial con duración excesiva para el contexto académico | Baja      | Media     |
| PERF-003      | Baseline Test         | Respuestas `400 Bad Request` por identificadores fuera de rango        | Alta      | Alta      |
| PERF-004      | Stress Test           | Degradación funcional bajo alta concurrencia                           | Alta      | Alta      |

---

## PERF-001 – Respuestas DUPLICATED por reutilización de identificadores

| Campo               | Descripción                                                                                                                                                                       |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Identificador       | PERF-001                                                                                                                                                                          |
| Escenario           | Ejecuciones iniciales de Baseline y Soak                                                                                                                                          |
| Evidencia           | Durante la ejecución se observaron respuestas `status=200 body='DUPLICATED'`.                                                                                                     |
| Impacto             | La prueba dejó de representar registros exitosos y afectó el cumplimiento de los checks funcionales definidos en k6.                                                              |
| Severidad           | Media                                                                                                                                                                             |
| Prioridad           | Alta                                                                                                                                                                              |
| Causa probable      | Reutilización de identificadores entre iteraciones o entre ejecuciones anteriores sobre la misma base H2 en memoria.                                                              |
| Propuesta de mejora | Generar identificadores únicos por escenario, usuario virtual, iteración y ejecución mediante `RUN_ID`. También se recomienda reiniciar el servicio antes de escenarios críticos. |
| Estado              | Corregido en el script de k6                                                                                                                                                      |

### Análisis

El endpoint `/register` valida si una persona ya fue registrada. Cuando el script reutiliza identificadores, el sistema responde `DUPLICATED`. Técnicamente el servicio no falla, pero el resultado funcional no corresponde al esperado para la prueba, que es recibir `VALID`.

---

## PERF-002 – Configuración inicial de Soak Test con duración excesiva

| Campo               | Descripción                                                                                                                                 |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Identificador       | PERF-002                                                                                                                                    |
| Escenario           | Soak Test                                                                                                                                   |
| Evidencia           | El escenario estaba configurado inicialmente con `100 VUs` durante `2h`.                                                                    |
| Impacto             | La prueba no era práctica para el contexto de entrega, dificultaba la generación de evidencias y retrasaba la comparación entre escenarios. |
| Severidad           | Baja                                                                                                                                        |
| Prioridad           | Media                                                                                                                                       |
| Causa probable      | Configuración de resistencia pensada para un ambiente más cercano a producción, no para una práctica académica local.                       |
| Propuesta de mejora | Ajustar el Soak Test a una duración controlada, manteniendo el objetivo de observar estabilidad durante carga sostenida.                    |
| Estado              | Ajustado para la entrega académica                                                                                                          |

### Análisis

El Soak Test busca evaluar estabilidad durante un periodo prolongado. Sin embargo, para el contexto académico se priorizó una ejecución reproducible y verificable en menor tiempo. Por esta razón se ajustó la duración conservando el enfoque de carga sostenida.

---

## PERF-003 – Respuestas 400 Bad Request por identificadores fuera de rango

| Campo               | Descripción                                                                                                                          |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| Identificador       | PERF-003                                                                                                                             |
| Escenario           | Baseline Test                                                                                                                        |
| Evidencia           | Se observaron respuestas `status=400 Bad Request` al generar identificadores basados en `Date.now()` concatenado con VU e iteración. |
| Impacto             | El backend rechazó solicitudes antes de ejecutar la lógica de negocio, invalidando la medición funcional del escenario.              |
| Severidad           | Alta                                                                                                                                 |
| Prioridad           | Alta                                                                                                                                 |
| Causa probable      | El campo `id` del backend esperaba un valor numérico dentro de un rango compatible con el tipo usado en Java.                        |
| Propuesta de mejora | Usar una fórmula de identificador controlada por escenario y ejecución, evitando valores numéricos excesivamente grandes.            |
| Estado              | Corregido en el script de k6                                                                                                         |

### Análisis

El error no correspondía a una caída del servicio, sino a datos de prueba no compatibles con el contrato del endpoint. El ajuste permitió generar identificadores únicos dentro de un rango válido para el backend.

---

## PERF-004 – Degradación funcional bajo alta concurrencia en Stress Test

| Campo               | Descripción                                                                                                                                                                 |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Identificador       | PERF-004                                                                                                                                                                    |
| Escenario           | Stress Test                                                                                                                                                                 |
| Evidencia           | El escenario Stress presentó `register_failed = 29,38 %` y `checks = 85,31 %`.                                                                                              |
| Impacto             | Aunque el endpoint mantuvo tiempos de respuesta aceptables y baja tasa de errores HTTP, una parte importante de las respuestas no cumplió la validación funcional esperada. |
| Severidad           | Alta                                                                                                                                                                        |
| Prioridad           | Alta                                                                                                                                                                        |
| Causa probable      | Posibles colisiones de datos, condiciones de concurrencia, validación de duplicados o falta de aislamiento entre registros bajo carga alta.                                 |
| Propuesta de mejora | Revisar la estrategia de generación de identificadores, reforzar el manejo de concurrencia, registrar respuestas no válidas y analizar la lógica de duplicados bajo carga.  |
| Estado              | Pendiente de análisis técnico detallado                                                                                                                                     |

### Análisis

El resultado muestra que el sistema puede mantenerse técnicamente disponible, pero presentar fallos desde el punto de vista funcional. Este defecto es relevante porque evidencia que la métrica HTTP por sí sola no es suficiente para evaluar la calidad del comportamiento bajo carga.

## Conclusión

Los defectos identificados muestran la importancia de validar no solo la disponibilidad HTTP del servicio, sino también la correctitud funcional de las respuestas. Las correcciones realizadas en el script permitieron estabilizar las pruebas, mientras que el escenario Stress deja una oportunidad de mejora para futuras iteraciones del sistema.
