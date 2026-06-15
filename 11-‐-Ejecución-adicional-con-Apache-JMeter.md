# Ejecución adicional con Apache JMeter

## Objetivo

Esta página documenta una ejecución adicional de pruebas de rendimiento usando Apache JMeter como herramienta complementaria a k6.

La evaluación oficial del proyecto se realizó principalmente con k6. Sin embargo, se incluye una ejecución adicional en JMeter para ampliar la evidencia técnica y comparar el comportamiento del endpoint `/register` usando otra herramienta de pruebas de carga.

## Servicio evaluado

El servicio evaluado corresponde al endpoint:

```http
POST /register
```

URL local:

```text
http://localhost:8080/register
```

## Archivo JMeter

El plan de pruebas se encuentra en:

```text
perf/jmeter/register_performance_jmeter.jmx
```

El plan ejecuta solicitudes HTTP tipo `POST` contra el endpoint `/register`, enviando datos en formato JSON y validando la respuesta del servicio.

## Ejecución

La prueba fue ejecutada desde Apache JMeter contra el servicio Spring Boot levantado localmente en el puerto `8080`.

También puede ejecutarse desde consola con el siguiente comando:

```powershell
jmeter -n -t perf/jmeter/register_performance_jmeter.jmx -l perf/results/jmeter-register-results.jtl -e -o perf/results/jmeter-report
```

## Resultados obtenidos

Los resultados fueron exportados desde JMeter en los archivos:

```text
perf/results/aggregate.csv
perf/results/summary.csv
```

## Resultado Aggregate Report

| Métrica         |          Valor |
| --------------- | -------------: |
| Label           | POST /register |
| Samples         |        744.349 |
| Average         |          27 ms |
| Median          |          27 ms |
| 90% Line        |          53 ms |
| 95% Line        |          55 ms |
| 99% Line        |          58 ms |
| Min             |           0 ms |
| Max             |         126 ms |
| Error %         |        1,043 % |
| Throughput      | 4.138,86 req/s |
| Received KB/sec |         690,87 |
| Sent KB/sec     |       1.024,97 |

## Resultado Summary Report

| Métrica         |          Valor |
| --------------- | -------------: |
| Samples         |        744.349 |
| Average         |          27 ms |
| Min             |           0 ms |
| Max             |         126 ms |
| Std. Dev.       |          16,95 |
| Error %         |        1,043 % |
| Throughput      | 4.138,86 req/s |
| Received KB/sec |         690,87 |
| Sent KB/sec     |       1.024,97 |
| Avg. Bytes      |          170,9 |

## Comparación con los SLO definidos

| SLO        | Valor esperado | Resultado JMeter | Cumple      |
| ---------- | -------------: | ---------------: | ----------- |
| p95        |       < 300 ms |            55 ms | Sí          |
| p99        |       < 800 ms |            58 ms | Sí          |
| Error rate |          < 1 % |          1,043 % | No          |
| Throughput |    Referencial |   4.138,86 req/s | Informativo |

## Análisis de resultados

La ejecución adicional con JMeter mostró un comportamiento positivo en términos de latencia. El percentil 95 fue de 55 ms y el percentil 99 fue de 58 ms, valores ampliamente inferiores a los SLO definidos para el proyecto.

El throughput fue de 4.138,86 solicitudes por segundo, lo cual indica que el endpoint logró procesar un volumen alto de solicitudes durante la prueba.

Sin embargo, el porcentaje de error fue de 1,043 %. Este valor queda ligeramente por encima del SLO definido de error rate menor al 1 %. Aunque la diferencia es baja, técnicamente el escenario no cumple completamente el SLO de errores.

## Interpretación técnica

Los resultados indican que el endpoint `/register` tiene buenos tiempos de respuesta bajo la ejecución realizada con JMeter. La latencia promedio fue de 27 ms y el tiempo máximo observado fue de 126 ms.

El principal punto de atención es el porcentaje de error. Al superar el umbral del 1 %, se debe revisar si los errores corresponden a:

* Respuestas funcionales diferentes de `VALID`.
* Registros duplicados.
* Datos inválidos enviados durante la prueba.
* Problemas de concurrencia.
* Saturación puntual del servicio.
* Configuración de assertions en JMeter.

## Relación con k6

La ejecución con JMeter complementa los resultados obtenidos con k6. Ambas herramientas permiten evaluar latencia, throughput y errores, aunque k6 fue la herramienta principal usada para validar los escenarios oficiales del proyecto.

JMeter se incluye como evidencia adicional para demostrar que el endpoint también puede evaluarse mediante una herramienta tradicional de pruebas de carga.

## Evidencias sugeridas

Para la entrega se pueden guardar las siguientes capturas:

```text
evidencias/13_jmeter_test_plan.png
evidencias/14_jmeter_summary_report.png
evidencias/15_jmeter_aggregate_report.png
evidencias/16_jmeter_html_report.png
```

## Conclusión

La ejecución adicional con Apache JMeter evidencia que el endpoint `/register` mantiene tiempos de respuesta bajos incluso con un volumen alto de solicitudes.

El sistema cumple los SLO de latencia p95 y p99. Sin embargo, el error rate fue de 1,043 %, por lo cual se identifica una desviación menor frente al SLO definido de errores menores al 1 %.

Esta prueba complementaria permite reforzar el análisis realizado con k6 y aporta una visión adicional del comportamiento del servicio bajo carga.
