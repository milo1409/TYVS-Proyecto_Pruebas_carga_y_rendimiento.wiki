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

| Escenario  | VUs máx. | Latencia promedio |       p95 |       p99 |     Throughput | Error HTTP |   Checks | Register failed |
| ---------- | -------: | ----------------: | --------: | --------: | -------------: | ---------: | -------: | --------------: |
| Baseline   |        1 |           1,62 ms |   2,20 ms |   2,90 ms |   593,61 req/s |        0 % |    100 % |             0 % |
| Load       |      200 |          89,17 ms | 246,86 ms | 270,78 ms | 1.916,49 req/s |   0,0019 % | 99,998 % |        0,0019 % |
| Stress     |      600 |         179,16 ms | 265,80 ms | 288,57 ms | 2.450,35 req/s |   0,0049 % |  85,31 % |         29,38 % |
| Spike      |      300 |          34,75 ms |  74,81 ms |  85,43 ms | 3.934,43 req/s |        0 % |    100 % |             0 % |
| Soak       |      100 |          24,44 ms |  26,57 ms |  30,27 ms | 4.050,77 req/s |        0 % |    100 % |             0 % |
| Regression |       20 |           4,48 ms |   5,55 ms |   6,35 ms | 4.197,26 req/s |   0,0041 % | 99,996 % |        0,0041 % |

## Análisis de latencia

La latencia aumentó conforme se incrementó la presión sobre el sistema. El escenario Baseline tuvo la menor latencia promedio, con 1,62 ms. El escenario Stress presentó la mayor latencia promedio, con 179,16 ms.

A pesar del aumento, todos los escenarios cumplieron los SLO de latencia definidos:

| Escenario  | p95 < 300 ms | p99 < 800 ms |
| ---------- | ------------ | ------------ |
| Baseline   | Sí           | Sí           |
| Load       | Sí           | Sí           |
| Stress     | Sí           | Sí           |
| Spike      | Sí           | Sí           |
| Soak       | Sí           | Sí           |
| Regression | Sí           | Sí           |

Esto indica que el sistema mantuvo tiempos de respuesta aceptables incluso bajo escenarios de alta concurrencia.

## Análisis de throughput

| Escenario  |     Throughput |
| ---------- | -------------: |
| Baseline   |   593,61 req/s |
| Load       | 1.916,49 req/s |
| Stress     | 2.450,35 req/s |
| Spike      | 3.934,43 req/s |
| Soak       | 4.050,77 req/s |
| Regression | 4.197,26 req/s |

El mayor throughput se observó en Regression, con 4.197,26 req/s. También se observaron valores altos en Soak y Spike. El escenario Load presentó menor throughput que Spike y Soak, aunque mantuvo cumplimiento de SLO.

## Análisis de errores HTTP

La tasa de errores HTTP se mantuvo por debajo del 1 % en todos los escenarios.

| Escenario  | Error HTTP |
| ---------- | ---------: |
| Baseline   |        0 % |
| Load       |   0,0019 % |
| Stress     |   0,0049 % |
| Spike      |        0 % |
| Soak       |        0 % |
| Regression |   0,0041 % |

Esto indica que el endpoint se mantuvo técnicamente disponible durante todas las pruebas.

## Análisis de validaciones funcionales

La métrica `register_failed` permite identificar si el endpoint respondió con el resultado funcional esperado.

| Escenario  |   Checks | Register failed | Interpretación        |
| ---------- | -------: | --------------: | --------------------- |
| Baseline   |    100 % |             0 % | Correcto              |
| Load       | 99,998 % |        0,0019 % | Correcto              |
| Stress     |  85,31 % |         29,38 % | Degradación funcional |
| Spike      |    100 % |             0 % | Correcto              |
| Soak       |    100 % |             0 % | Correcto              |
| Regression | 99,996 % |        0,0041 % | Correcto              |

El único escenario que no cumple el SLO funcional es Stress. Aunque la latencia y el error HTTP fueron aceptables, el porcentaje de fallos funcionales fue alto.

## Cumplimiento de SLO

| Escenario  | p95 < 300 ms | p99 < 800 ms | Error HTTP < 1 % | Register failed < 1 % | Cumple SLO global |
| ---------- | ------------ | ------------ | ---------------- | --------------------- | ----------------- |
| Baseline   | Sí           | Sí           | Sí               | Sí                    | Sí                |
| Load       | Sí           | Sí           | Sí               | Sí                    | Sí                |
| Stress     | Sí           | Sí           | Sí               | No                    | No                |
| Spike      | Sí           | Sí           | Sí               | Sí                    | Sí                |
| Soak       | Sí           | Sí           | Sí               | Sí                    | Sí                |
| Regression | Sí           | Sí           | Sí               | Sí                    | Sí                |

## Conclusión comparativa

El sistema cumple los SLO de latencia y tasa de errores HTTP en todos los escenarios. Esto demuestra que el endpoint mantiene disponibilidad técnica y tiempos de respuesta aceptables.

Sin embargo, el escenario Stress no cumple el SLO funcional debido al incremento de `register_failed`. Esto evidencia que el principal riesgo no está en la indisponibilidad del servicio, sino en la correctitud funcional bajo condiciones de alta concurrencia.

En términos generales, el sistema presenta buen comportamiento en Baseline, Load, Spike, Soak y Regression. El escenario que requiere mayor atención técnica es Stress.
