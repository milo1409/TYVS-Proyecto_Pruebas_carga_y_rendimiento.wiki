# Ejecución adicional con Apache JMeter

## Objetivo

Esta página documenta una ejecución adicional de pruebas de rendimiento usando Apache JMeter como herramienta complementaria a k6.

La evaluación oficial del proyecto se realizó principalmente con k6. Sin embargo, se incluye un plan de pruebas en JMeter para ampliar la evidencia técnica y comparar el comportamiento del endpoint `/register` usando otra herramienta de pruebas de carga.

## Servicio evaluado

El servicio evaluado corresponde al endpoint:

```http
POST /register
```

URL local:

```text
http://localhost:8080/register
```

Cuerpo de la petición:

```json
{
  "name": "JMeter User",
  "id": 12345678,
  "age": 30,
  "gender": "MALE",
  "alive": true
}
```

## Archivo JMeter

El plan de pruebas se encuentra en:

```text
perf/jmeter/register_performance_jmeter.jmx
```

Este archivo contiene escenarios equivalentes a los utilizados en k6:

| Escenario       | Configuración                    |
| --------------- | -------------------------------- |
| Baseline Test   | 1 usuario durante 30 segundos    |
| Load Test       | 20 usuarios durante 120 segundos |
| Stress Test     | 80 usuarios durante 150 segundos |
| Spike Test      | 100 usuarios durante 60 segundos |
| Soak Test       | 10 usuarios durante 180 segundos |
| Regression Test | 10 usuarios durante 60 segundos  |

## Componentes del plan JMeter

El archivo `.jmx` incluye los siguientes elementos:

| Componente             | Descripción                                                     |
| ---------------------- | --------------------------------------------------------------- |
| Test Plan              | Contiene la configuración general de la prueba                  |
| User Defined Variables | Define `PROTOCOL`, `SERVER` y `PORT`                            |
| HTTP Request Defaults  | Configura el host `localhost`, puerto `8080` y protocolo `http` |
| HTTP Header Manager    | Agrega `Content-Type: application/json`                         |
| Thread Groups          | Define los escenarios de carga                                  |
| HTTP Request           | Ejecuta `POST /register`                                        |
| Response Assertion     | Valida código HTTP `200`                                        |
| Response Assertion     | Valida que la respuesta contenga `VALID`                        |
| Summary Report         | Muestra resumen de resultados                                   |
| Aggregate Report       | Muestra métricas agregadas                                      |

## Variables usadas

| Variable   | Valor       |
| ---------- | ----------- |
| `PROTOCOL` | `http`      |
| `SERVER`   | `localhost` |
| `PORT`     | `8080`      |

Estas variables permiten modificar fácilmente el destino de la prueba sin cambiar cada petición HTTP.

## Generación de identificadores

El archivo JMeter genera identificadores aleatorios para evitar duplicados en el endpoint `/register`.

El campo `id` usa un valor aleatorio dentro de un rango compatible con el backend:

```text
${__Random(10000000,199999999,)}
```

Esto reduce el riesgo de respuestas `DUPLICATED` durante la ejecución.

## Ejecución desde interfaz gráfica

Para ejecutar desde la interfaz de JMeter:

1. Abrir Apache JMeter.
2. Seleccionar `File > Open`.
3. Abrir el archivo:

```text
perf/jmeter/register_performance_jmeter.jmx
```

4. Verificar que el servicio Spring Boot esté ejecutándose en:

```text
http://localhost:8080
```

5. Ejecutar el plan con el botón verde de inicio.
6. Revisar los resultados en `Summary Report` y `Aggregate Report`.

## Ejecución desde consola

También se puede ejecutar en modo no gráfico.

Desde la raíz del repositorio:

```powershell
jmeter -n -t perf/jmeter/register_performance_jmeter.jmx -l perf/results/jmeter-register-results.jtl -e -o perf/results/jmeter-report
```

Parámetros usados:

| Parámetro | Descripción                             |
| --------- | --------------------------------------- |
| `-n`      | Ejecuta JMeter en modo no gráfico       |
| `-t`      | Indica el archivo `.jmx`                |
| `-l`      | Guarda los resultados en formato `.jtl` |
| `-e`      | Genera reporte HTML                     |
| `-o`      | Define la carpeta de salida del reporte |

## Resultados esperados

Después de ejecutar JMeter, se esperan los siguientes archivos o carpetas:

```text
perf/results/jmeter-register-results.jtl
perf/results/jmeter-report/
```

El archivo `.jtl` contiene los resultados crudos de la ejecución. La carpeta `jmeter-report` contiene un reporte HTML con gráficas y métricas agregadas.

## Métricas analizadas en JMeter

Las métricas principales a revisar son:

| Métrica         | Descripción                            |
| --------------- | -------------------------------------- |
| Samples         | Número total de solicitudes ejecutadas |
| Average         | Latencia promedio                      |
| Min             | Tiempo mínimo                          |
| Max             | Tiempo máximo                          |
| Std. Dev.       | Desviación estándar                    |
| Error %         | Porcentaje de errores                  |
| Throughput      | Solicitudes por segundo                |
| Received KB/sec | Volumen recibido por segundo           |
| Sent KB/sec     | Volumen enviado por segundo            |

## Relación con los SLO del proyecto

Los SLO principales del proyecto son:

| SLO                               | Valor esperado |
| --------------------------------- | -------------: |
| p95                               |       < 300 ms |
| p99                               |       < 800 ms |
| Error rate                        |          < 1 % |
| Validaciones funcionales fallidas |          < 1 % |

En JMeter se valida principalmente:

* Latencia promedio.
* Throughput.
* Porcentaje de errores.
* Código HTTP 200.
* Respuesta funcional `VALID`.

## Evidencias sugeridas

Para la entrega se pueden guardar las siguientes capturas:

```text
evidencias/13_jmeter_test_plan.png
evidencias/14_jmeter_summary_report.png
evidencias/15_jmeter_aggregate_report.png
evidencias/16_jmeter_html_report.png
```

## Conclusión

La ejecución adicional con Apache JMeter complementa la evaluación realizada con k6. Aunque k6 fue la herramienta principal del proyecto, JMeter permite validar el mismo endpoint desde una herramienta ampliamente utilizada en pruebas de carga tradicionales.

Esta evidencia adicional fortalece el análisis del sistema, permite comparar métricas y demuestra que el endpoint `/register` puede ser evaluado con diferentes herramientas de rendimiento.
