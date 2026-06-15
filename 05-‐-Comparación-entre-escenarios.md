# Comparación entre escenarios

## Objetivo

Esta sección compara los resultados obtenidos en los diferentes escenarios de prueba con el fin de identificar cambios en el comportamiento del sistema a medida que aumenta la carga.

Los escenarios comparados son:

* Baseline.
* Load.
* Stress.
* Spike.
* Soak.
* Regression.

## Comparación general

| Escenario  | VUs máx. | Latencia promedio |       p95 |     Throughput | Error HTTP |  Checks | Register failed |
| ---------- | -------: | ----------------: | --------: | -------------: | ---------: | ------: | --------------: |
| Baseline   |        1 |           1,70 ms |   2,53 ms |   557,46 req/s |        0 % |   100 % |             0 % |
| Load       |      200 |          42,18 ms |  52,79 ms | 4.041,45 req/s |        0 % |   100 % |             0 % |
| Stress     |      600 |         115,59 ms | 167,60 ms | 3.795,16 req/s |        0 % | 85,86 % |         28,28 % |
| Spike      |      300 |          33,99 ms |  71,72 ms | 4.023,56 req/s |        0 % | 61,80 % |         76,39 % |
| Soak       |      100 |          24,31 ms |  26,56 ms | 4.071,39 req/s |        0 % | 99,25 % |          1,51 % |
| Regression |       20 |           4,49 ms |   5,58 ms | 4.238,89 req/s |        0 % |   100 % |             0 % |

## Análisis de latencia

La latencia aumentó de forma progresiva en los escenarios con mayor carga:

* Baseline tuvo la menor latencia promedio: 1,70 ms.
* Load aumentó a 42,18 ms.
* Stress presentó la mayor latencia promedio: 115,59 ms.
* Spike tuvo una latencia promedio de 33,99 ms.
* Soak mantuvo una latencia promedio baja de 24,31 ms.
* Regression fue estable, con 4,49 ms.

El escenario Stress fue el más exigente en términos de latencia. Aunque el p95 de 167,60 ms se mantuvo por debajo del SLO de 300 ms, el aumento frente a Baseline y Load evidencia degradación esperada bajo alta concurrencia.

## Análisis de throughput

El throughput se mantuvo alto en los escenarios de mayor carga:

| Escenario  |     Throughput |
| ---------- | -------------: |
| Baseline   |   557,46 req/s |
| Load       | 4.041,45 req/s |
| Stress     | 3.795,16 req/s |
| Spike      | 4.023,56 req/s |
| Soak       | 4.071,39 req/s |
| Regression | 4.238,89 req/s |

El sistema logró procesar más de 4.000 solicitudes por segundo en Load, Spike, Soak y Regression. Sin embargo, en Stress el throughput bajó a 3.795,16 req/s, lo cual puede indicar que el sistema empezó a acercarse a un punto de saturación bajo alta concurrencia.

## Análisis de errores HTTP

Todos los escenarios presentaron una tasa de errores HTTP de 0 %.

Esto indica que el endpoint se mantuvo disponible y respondió técnicamente a las solicitudes, incluso bajo escenarios de carga alta o picos de usuarios.

Sin embargo, la ausencia de errores HTTP no implica que el comportamiento funcional sea completamente correcto. Por esta razón se revisa también la métrica `register_failed`.

## Análisis de validaciones funcionales

| Escenario  |  Checks | Register failed | Interpretación                |
| ---------- | ------: | --------------: | ----------------------------- |
| Baseline   |   100 % |             0 % | Correcto                      |
| Load       |   100 % |             0 % | Correcto                      |
| Stress     | 85,86 % |         28,28 % | Degradación funcional         |
| Spike      | 61,80 % |         76,39 % | Falla funcional significativa |
| Soak       | 99,25 % |          1,51 % | Falla leve sobre el SLO       |
| Regression |   100 % |             0 % | Correcto                      |

Los resultados muestran que el sistema se comportó correctamente en Baseline, Load y Regression. En estos escenarios, las respuestas cumplieron las validaciones esperadas.

En cambio, Stress, Spike y Soak presentaron fallos funcionales. El caso más crítico fue Spike, donde `register_failed` alcanzó 76,39 %. Esto indica que el sistema puede responder HTTP 200, pero no necesariamente con el resultado funcional esperado.

## Cumplimiento de SLO

| Escenario  | p95 < 300 ms | Error HTTP < 1 % | Register failed < 1 % | Cumple SLO global |
| ---------- | ------------ | ---------------- | --------------------- | ----------------- |
| Baseline   | Sí           | Sí               | Sí                    | Sí                |
| Load       | Sí           | Sí               | Sí                    | Sí                |
| Stress     | Sí           | Sí               | No                    | No                |
| Spike      | Sí           | Sí               | No                    | No                |
| Soak       | Sí           | Sí               | No                    | No                |
| Regression | Sí           | Sí               | Sí                    | Sí                |

## Conclusión comparativa

El sistema cumple los SLO de latencia y error HTTP en todos los escenarios evaluados. Esto indica que el endpoint mantiene disponibilidad técnica y tiempos de respuesta aceptables.

No obstante, los escenarios Stress, Spike y Soak no cumplen el SLO funcional asociado a `register_failed`. Esto evidencia que el principal riesgo no está en la caída del servicio, sino en la consistencia funcional de las respuestas bajo condiciones de alta concurrencia, picos de carga o ejecución sostenida.

La comparación permite concluir que el sistema es rápido y disponible, pero requiere mejoras en el manejo de datos únicos, validación de duplicados y control de concurrencia para garantizar respuestas funcionalmente correctas bajo carga.
