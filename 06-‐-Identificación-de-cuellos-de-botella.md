# Identificación de cuellos de botella

## Objetivo

Esta sección presenta los posibles cuellos de botella identificados a partir del análisis de las métricas obtenidas durante las pruebas de carga y rendimiento.

El análisis considera:

* Latencia promedio.
* Percentil 95.
* Throughput.
* Tasa de errores HTTP.
* Checks funcionales.
* Métrica personalizada `register_failed`.

## Hallazgos principales

Los resultados evidencian que el endpoint `/register` mantuvo disponibilidad técnica durante todos los escenarios, ya que la tasa de errores HTTP fue 0 %. Sin embargo, en escenarios de alta concurrencia se observaron fallos funcionales asociados a respuestas diferentes de `VALID`.

Esto permite distinguir dos niveles de comportamiento:

| Nivel                  | Resultado observado                                                     |
| ---------------------- | ----------------------------------------------------------------------- |
| Disponibilidad técnica | El endpoint respondió HTTP 200 en todos los escenarios                  |
| Correctitud funcional  | Algunas respuestas no cumplieron la validación esperada bajo carga alta |

## Cuello de botella 1 – Manejo de datos únicos bajo concurrencia

### Evidencia

En los escenarios Stress, Spike y Soak aumentó la métrica `register_failed`.

| Escenario | Register failed |
| --------- | --------------: |
| Soak      |          1,51 % |
| Stress    |         28,28 % |
| Spike     |         76,39 % |

### Interpretación

El sistema respondió HTTP 200, pero muchas respuestas no fueron `VALID`. Esto sugiere que, bajo concurrencia, se están generando o reutilizando identificadores que el sistema interpreta como duplicados.

Este comportamiento puede estar relacionado con:

* Datos de prueba reutilizados.
* Colisiones en la generación de IDs.
* Persistencia de registros entre ejecuciones.
* Falta de aislamiento de datos entre escenarios.
* Restricciones de unicidad en la base H2.

### Impacto

La prueba deja de representar únicamente registros exitosos. Aunque el sistema responde, la operación evaluada no siempre cumple la expectativa funcional.

### Mejora propuesta

* Generar IDs únicos por escenario, usuario virtual e iteración.
* Usar una variable `RUN_ID` distinta por ejecución.
* Reiniciar la base en memoria antes de escenarios críticos.
* Separar datasets por escenario.
* Registrar en logs el ID enviado cuando la respuesta sea diferente de `VALID`.

## Cuello de botella 2 – Degradación de latencia bajo alta concurrencia

### Evidencia

El escenario Stress presentó la mayor latencia promedio y el mayor p95.

| Escenario | Latencia promedio |       p95 |
| --------- | ----------------: | --------: |
| Baseline  |           1,70 ms |   2,53 ms |
| Load      |          42,18 ms |  52,79 ms |
| Stress    |         115,59 ms | 167,60 ms |

### Interpretación

Aunque el p95 de Stress se mantuvo por debajo del SLO de 300 ms, el incremento respecto a Baseline y Load indica una degradación progresiva del tiempo de respuesta.

Esto puede deberse a:

* Mayor presión sobre el servidor embebido Tomcat.
* Mayor concurrencia sobre la lógica de registro.
* Mayor número de operaciones sobre la base H2.
* Saturación parcial de CPU, memoria o threads durante la prueba.

### Impacto

El sistema aún cumple el SLO de latencia, pero muestra una tendencia de degradación que podría agravarse con mayor carga o en un ambiente con recursos limitados.

### Mejora propuesta

* Monitorear CPU, memoria, threads y garbage collection durante Stress Test.
* Revisar configuración del servidor embebido.
* Evaluar límites de conexión.
* Optimizar la lógica de validación de duplicados.
* Comparar resultados en ambiente local frente a un ambiente controlado más cercano a producción.

## Cuello de botella 3 – Comportamiento ante picos repentinos de carga

### Evidencia

El escenario Spike presentó el peor comportamiento funcional:

| Métrica         |          Valor |
| --------------- | -------------: |
| Checks          |        61,80 % |
| Register failed |        76,39 % |
| Error HTTP      |            0 % |
| Throughput      | 4.023,56 req/s |

### Interpretación

El endpoint no cayó técnicamente, pero el resultado funcional se degradó de forma importante. Esto indica que el sistema puede aceptar y responder solicitudes, pero no garantiza que todas las operaciones resulten exitosas desde el punto de vista de negocio.

Este comportamiento es relevante porque los picos de carga suelen ocurrir en situaciones reales, por ejemplo, cuando muchos usuarios intentan registrar información al mismo tiempo.

### Impacto

El usuario podría recibir respuestas no esperadas, como registros duplicados, a pesar de que el servicio se mantenga disponible.

### Mejora propuesta

* Implementar control más robusto de concurrencia.
* Usar generación de identificadores única desde el backend.
* Validar idempotencia de la operación de registro.
* Implementar manejo explícito de duplicados con códigos HTTP diferenciados.
* Evaluar mecanismos de cola o limitación de tasa si el sistema recibe picos bruscos.

## Cuello de botella 4 – Falta de observabilidad de infraestructura

### Evidencia

Los resultados de k6 muestran métricas de aplicación, pero no incluyen métricas de infraestructura como:

* CPU.
* Memoria.
* Uso de disco.
* Threads activos.
* Garbage collection.
* Uso de conexiones.
* Métricas internas de H2.

### Interpretación

Sin métricas de infraestructura no es posible confirmar con precisión si la degradación se debe a CPU, memoria, base de datos, threads o lógica de negocio.

### Impacto

El diagnóstico queda limitado a una inferencia basada en métricas externas del cliente de carga.

### Mejora propuesta

* Monitorear CPU y memoria durante la ejecución.
* Registrar logs del backend durante escenarios Stress y Spike.
* Integrar métricas con herramientas como VisualVM, JConsole, Micrometer o Actuator.
* Correlacionar timestamps de k6 con logs del servicio Spring Boot.

## Conclusión

El principal cuello de botella identificado no corresponde a indisponibilidad del endpoint, ya que la tasa de error HTTP fue 0 % en todos los escenarios.

El mayor riesgo se encuentra en la correctitud funcional bajo alta concurrencia. Los escenarios Stress, Spike y Soak evidenciaron respuestas funcionales no esperadas, principalmente asociadas a duplicidad o validaciones fallidas.

Adicionalmente, se observó una degradación progresiva de latencia en escenarios de mayor carga, especialmente en Stress. Aunque los tiempos permanecieron dentro de los SLO definidos, la tendencia debe ser monitoreada en futuras ejecuciones.
