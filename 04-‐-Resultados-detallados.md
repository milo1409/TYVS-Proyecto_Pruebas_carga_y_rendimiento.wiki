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

## Tabla general de resultados

| Escenario  | VUs máx. |  Requests | Latencia promedio |       p95 |       p99 |     Throughput | Error HTTP |   Checks | Register failed | Cumple SLO |
| ---------- | -------: | --------: | ----------------: | --------: | --------: | -------------: | ---------: | -------: | --------------: | ---------- |
| Baseline   |        1 |    17.809 |           1,62 ms |   2,20 ms |   2,90 ms |   593,61 req/s |        0 % |    100 % |             0 % | Sí         |
| Load       |      200 | 1.609.853 |          89,17 ms | 246,86 ms | 270,78 ms | 1.916,49 req/s |   0,0019 % | 99,998 % |        0,0019 % | Sí         |
| Stress     |      600 | 1.470.218 |         179,16 ms | 265,80 ms | 288,57 ms | 2.450,35 req/s |   0,0049 % |  85,31 % |         29,38 % | No         |
| Spike      |      300 |   944.268 |          34,75 ms |  74,81 ms |  85,43 ms | 3.934,43 req/s |        0 % |    100 % |             0 % | Sí         |
| Soak       |      100 | 2.430.539 |          24,44 ms |  26,57 ms |  30,27 ms | 4.050,77 req/s |        0 % |    100 % |             0 % | Sí         |
| Regression |       20 | 1.259.194 |           4,48 ms |   5,55 ms |   6,35 ms | 4.197,26 req/s |   0,0041 % | 99,996 % |        0,0041 % | Sí         |

## Resultado Baseline Test

El escenario Baseline se ejecutó con una carga mínima de 1 usuario virtual. El objetivo fue establecer una línea base del comportamiento del endpoint `/register`.

| Métrica           |        Valor |
| ----------------- | -----------: |
| Requests          |       17.809 |
| Latencia promedio |      1,62 ms |
| p95               |      2,20 ms |
| p99               |      2,90 ms |
| Throughput        | 593,61 req/s |
| Error HTTP        |          0 % |
| Checks            |        100 % |
| Register failed   |          0 % |

### Interpretación

El escenario Baseline presentó un comportamiento estable. La latencia promedio fue muy baja y los percentiles p95 y p99 estuvieron ampliamente por debajo de los SLO definidos. No se presentaron errores HTTP ni fallos funcionales.

## Resultado Load Test

El escenario Load evaluó el comportamiento del sistema bajo carga esperada y progresiva.

| Métrica           |          Valor |
| ----------------- | -------------: |
| Requests          |      1.609.853 |
| Latencia promedio |       89,17 ms |
| p95               |      246,86 ms |
| p99               |      270,78 ms |
| Throughput        | 1.916,49 req/s |
| Error HTTP        |       0,0019 % |
| Checks            |       99,998 % |
| Register failed   |       0,0019 % |

### Interpretación

El sistema mantuvo estabilidad bajo carga esperada. Aunque la latencia aumentó frente al Baseline, los valores de p95 y p99 permanecieron dentro de los SLO definidos. La tasa de errores fue inferior al 1 %, por lo cual el escenario cumple los criterios establecidos.

## Resultado Stress Test

El escenario Stress evaluó el comportamiento del sistema bajo una carga superior a la esperada.

| Métrica           |          Valor |
| ----------------- | -------------: |
| Requests          |      1.470.218 |
| Latencia promedio |      179,16 ms |
| p95               |      265,80 ms |
| p99               |      288,57 ms |
| Throughput        | 2.450,35 req/s |
| Error HTTP        |       0,0049 % |
| Checks            |        85,31 % |
| Register failed   |        29,38 % |

### Interpretación

El escenario Stress mantuvo tiempos de respuesta dentro de los SLO de latencia. El p95 fue menor a 300 ms y el p99 fue menor a 800 ms. Sin embargo, el escenario no cumple el SLO funcional, ya que la métrica `register_failed` alcanzó 29,38 %. Esto indica que el endpoint se mantuvo disponible, pero una parte significativa de las respuestas no cumplió la validación funcional esperada.

## Resultado Spike Test

El escenario Spike evaluó la respuesta del sistema ante un aumento repentino de usuarios virtuales.

| Métrica           |          Valor |
| ----------------- | -------------: |
| Requests          |        944.268 |
| Latencia promedio |       34,75 ms |
| p95               |       74,81 ms |
| p99               |       85,43 ms |
| Throughput        | 3.934,43 req/s |
| Error HTTP        |            0 % |
| Checks            |          100 % |
| Register failed   |            0 % |

### Interpretación

El sistema respondió adecuadamente ante el pico de carga. Los tiempos de respuesta se mantuvieron dentro de los SLO definidos y no se presentaron errores HTTP ni fallos funcionales. Este resultado evidencia que el sistema pudo absorber el incremento repentino de usuarios sin degradación funcional.

## Resultado Soak Test

El escenario Soak evaluó la estabilidad del sistema durante una ejecución sostenida.

| Métrica           |          Valor |
| ----------------- | -------------: |
| Requests          |      2.430.539 |
| Latencia promedio |       24,44 ms |
| p95               |       26,57 ms |
| p99               |       30,27 ms |
| Throughput        | 4.050,77 req/s |
| Error HTTP        |            0 % |
| Checks            |          100 % |
| Register failed   |            0 % |

### Interpretación

El sistema mantuvo estabilidad durante carga sostenida. La latencia promedio, p95 y p99 estuvieron dentro de los SLO definidos. No se observaron errores HTTP ni fallos funcionales, lo cual indica un comportamiento estable durante la ejecución prolongada.

## Resultado Regression Test

El escenario Regression se ejecutó como una prueba controlada para comparar el comportamiento del sistema frente a futuras versiones.

| Métrica           |          Valor |
| ----------------- | -------------: |
| Requests          |      1.259.194 |
| Latencia promedio |        4,48 ms |
| p95               |        5,55 ms |
| p99               |        6,35 ms |
| Throughput        | 4.197,26 req/s |
| Error HTTP        |       0,0041 % |
| Checks            |       99,996 % |
| Register failed   |       0,0041 % |

### Interpretación

El escenario de regresión presentó resultados positivos. La latencia fue baja, el throughput fue alto y la tasa de error se mantuvo por debajo del 1 %. Este escenario puede usarse como referencia para comparar futuras ejecuciones después de cambios en el sistema.
