# Resultados detallados

## Objetivo

Esta sección presenta los resultados obtenidos durante la ejecución de los escenarios de pruebas de carga y rendimiento configurados con k6.

Los resultados fueron generados a partir de los archivos almacenados en:

```text
perf/results/
```

Archivos analizados:

```text
baseline-summary.json
load-summary.json
stress-summary.json
spike-summary.json
soak-summary.json
regression-summary.json
```

## Métricas evaluadas

En cada escenario se analizaron las siguientes métricas:

| Métrica           | Descripción                               |
| ----------------- | ----------------------------------------- |
| Latencia promedio | Tiempo promedio de respuesta del endpoint |
| p95               | Percentil 95 del tiempo de respuesta      |
| p99               | Percentil 99 del tiempo de respuesta      |
| Throughput        | Solicitudes procesadas por segundo        |
| Error rate HTTP   | Porcentaje de errores HTTP                |
| Checks            | Validaciones funcionales exitosas         |
| Register failed   | Tasa de fallos funcionales personalizados |

> Nota: los archivos de resumen generados por k6 incluyen `avg`, `min`, `med`, `max`, `p(90)` y `p(95)`. El valor exacto de `p99` no quedó exportado en los JSON actuales, aunque el threshold `p(99)<800` fue configurado en el script. Para futuras ejecuciones se recomienda agregar `p(99)` a `summaryTrendStats`.

## Tabla de resultados

| Escenario  | VUs máx. |  Requests | Latencia promedio |       p95 |          p99 |     Throughput | Error HTTP |  Checks | Register failed | Cumple SLO |
| ---------- | -------: | --------: | ----------------: | --------: | -----------: | -------------: | ---------: | ------: | --------------: | ---------- |
| Baseline   |        1 |    16.725 |           1,70 ms |   2,53 ms | No exportado |   557,46 req/s |        0 % |   100 % |             0 % | Sí         |
| Load       |      200 | 3.394.826 |          42,18 ms |  52,79 ms | No exportado | 4.041,45 req/s |        0 % |   100 % |             0 % | Sí         |
| Stress     |      600 | 2.277.100 |         115,59 ms | 167,60 ms | No exportado | 3.795,16 req/s |        0 % | 85,86 % |         28,28 % | No         |
| Spike      |      300 |   965.664 |          33,99 ms |  71,72 ms | No exportado | 4.023,56 req/s |        0 % | 61,80 % |         76,39 % | No         |
| Soak       |      100 | 2.442.916 |          24,31 ms |  26,56 ms | No exportado | 4.071,39 req/s |        0 % | 99,25 % |          1,51 % | No         |
| Regression |       20 | 1.271.681 |           4,49 ms |   5,58 ms | No exportado | 4.238,89 req/s |        0 % |   100 % |             0 % | Sí         |

## Resultado Baseline Test

El escenario Baseline se ejecutó con una carga mínima de 1 usuario virtual. El objetivo fue establecer una línea base del comportamiento del endpoint `/register`.

Resultados principales:

| Métrica           |        Valor |
| ----------------- | -----------: |
| Requests          |       16.725 |
| Latencia promedio |      1,70 ms |
| p95               |      2,53 ms |
| Throughput        | 557,46 req/s |
| Error HTTP        |          0 % |
| Checks            |        100 % |
| Register failed   |          0 % |

Interpretación:

El escenario Baseline presentó un comportamiento estable. La latencia promedio fue baja y el percentil 95 estuvo muy por debajo del SLO definido de 300 ms. No se presentaron errores HTTP ni fallos funcionales.

## Resultado Load Test

El escenario Load evaluó el comportamiento del sistema bajo carga esperada y progresiva.

Resultados principales:

| Métrica           |          Valor |
| ----------------- | -------------: |
| Requests          |      3.394.826 |
| Latencia promedio |       42,18 ms |
| p95               |       52,79 ms |
| Throughput        | 4.041,45 req/s |
| Error HTTP        |            0 % |
| Checks            |          100 % |
| Register failed   |            0 % |

Interpretación:

El sistema mantuvo estabilidad bajo carga esperada. Aunque la latencia aumentó respecto al Baseline, los valores permanecieron dentro de los SLO definidos. El endpoint respondió correctamente y todas las validaciones funcionales fueron exitosas.

## Resultado Stress Test

El escenario Stress evaluó el comportamiento del sistema bajo una carga superior a la esperada.

Resultados principales:

| Métrica           |          Valor |
| ----------------- | -------------: |
| Requests          |      2.277.100 |
| Latencia promedio |      115,59 ms |
| p95               |      167,60 ms |
| Throughput        | 3.795,16 req/s |
| Error HTTP        |            0 % |
| Checks            |        85,86 % |
| Register failed   |        28,28 % |

Interpretación:

El sistema mantuvo respuestas HTTP exitosas, ya que el error rate HTTP fue 0 %. Sin embargo, el porcentaje de checks disminuyó y la métrica `register_failed` aumentó a 28,28 %. Esto indica que, aunque el endpoint seguía disponible, una parte importante de las respuestas no cumplió la validación funcional esperada.

## Resultado Spike Test

El escenario Spike evaluó la respuesta del sistema ante un incremento repentino de usuarios virtuales.

Resultados principales:

| Métrica           |          Valor |
| ----------------- | -------------: |
| Requests          |        965.664 |
| Latencia promedio |       33,99 ms |
| p95               |       71,72 ms |
| Throughput        | 4.023,56 req/s |
| Error HTTP        |            0 % |
| Checks            |        61,80 % |
| Register failed   |        76,39 % |

Interpretación:

El sistema respondió HTTP 200 durante el pico, pero el resultado funcional se degradó significativamente. El alto valor de `register_failed` indica que muchas respuestas no fueron `VALID`. Esto evidencia un problema asociado al manejo de datos únicos, concurrencia o reglas de duplicidad bajo picos de carga.

## Resultado Soak Test

El escenario Soak evaluó la estabilidad del sistema durante una ejecución sostenida.

Resultados principales:

| Métrica           |          Valor |
| ----------------- | -------------: |
| Requests          |      2.442.916 |
| Latencia promedio |       24,31 ms |
| p95               |       26,56 ms |
| Throughput        | 4.071,39 req/s |
| Error HTTP        |            0 % |
| Checks            |        99,25 % |
| Register failed   |         1,51 % |

Interpretación:

El sistema mantuvo tiempos de respuesta bajos y una tasa de error HTTP de 0 %. Sin embargo, el valor de `register_failed` fue 1,51 %, superando el SLO definido de menos del 1 %. Esto indica que el sistema fue estable técnicamente, pero presentó fallos funcionales durante la carga sostenida.

## Resultado Regression Test

El escenario Regression se ejecutó como una prueba controlada para comparar el comportamiento del sistema frente a futuras versiones.

Resultados principales:

| Métrica           |          Valor |
| ----------------- | -------------: |
| Requests          |      1.271.681 |
| Latencia promedio |        4,49 ms |
| p95               |        5,58 ms |
| Throughput        | 4.238,89 req/s |
| Error HTTP        |            0 % |
| Checks            |          100 % |
| Register failed   |            0 % |

Interpretación:

El escenario de regresión presentó resultados positivos. La latencia fue baja, el throughput fue alto y no se observaron errores HTTP ni fallos funcionales. Este resultado puede usarse como referencia para comparar futuras ejecuciones después de cambios en el sistema.
