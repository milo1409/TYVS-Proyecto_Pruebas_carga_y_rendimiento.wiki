# Identificación de cuellos de botella

## Objetivo

Esta sección presenta los posibles cuellos de botella identificados a partir del análisis de los resultados obtenidos durante las pruebas de carga y rendimiento.

El análisis considera:

* Latencia promedio.
* Percentil 95.
* Percentil 99.
* Throughput.
* Error HTTP.
* Checks funcionales.
* Métrica personalizada `register_failed`.

## Hallazgo principal

El sistema mantuvo disponibilidad técnica durante todos los escenarios, ya que la tasa de errores HTTP fue menor al 1 %. Además, los percentiles p95 y p99 estuvieron por debajo de los SLO definidos.

Sin embargo, el escenario Stress presentó degradación funcional. Aunque el endpoint respondió en tiempos aceptables, la métrica `register_failed` alcanzó 29,38 %, lo cual indica que una parte importante de las respuestas no cumplió la validación funcional esperada.

## Cuello de botella 1 – Correctitud funcional bajo alta concurrencia

### Evidencia

| Escenario  |   Checks | Register failed |
| ---------- | -------: | --------------: |
| Baseline   |    100 % |             0 % |
| Load       | 99,998 % |        0,0019 % |
| Stress     |  85,31 % |         29,38 % |
| Spike      |    100 % |             0 % |
| Soak       |    100 % |             0 % |
| Regression | 99,996 % |        0,0041 % |

### Interpretación

El escenario Stress fue el único que presentó una degradación funcional significativa. Esto significa que el endpoint respondió, pero no siempre entregó la respuesta esperada por el script de prueba.

Este comportamiento puede estar relacionado con:

* Colisiones en datos de prueba bajo alta concurrencia.
* Reutilización de identificadores.
* Condiciones de carrera en la validación de registros.
* Persistencia de datos entre ejecuciones.
* Falta de aislamiento de datos por escenario.
* Lógica de negocio sensible a duplicados.

### Impacto

El sistema puede parecer disponible desde el punto de vista HTTP, pero no necesariamente correcto desde el punto de vista funcional. Esto afecta la confiabilidad de la operación `/register` cuando se somete a una carga elevada.

### Propuesta de mejora

* Generar identificadores únicos desde el backend o mediante una estrategia más robusta en k6.
* Separar datasets por escenario.
* Reiniciar o aislar la base de datos antes de escenarios críticos.
* Registrar en logs los IDs que producen respuestas diferentes de `VALID`.
* Implementar manejo explícito de duplicados con códigos HTTP diferenciados.

## Cuello de botella 2 – Aumento de latencia bajo Stress Test

### Evidencia

| Escenario | Latencia promedio |       p95 |       p99 |
| --------- | ----------------: | --------: | --------: |
| Baseline  |           1,62 ms |   2,20 ms |   2,90 ms |
| Load      |          89,17 ms | 246,86 ms | 270,78 ms |
| Stress    |         179,16 ms | 265,80 ms | 288,57 ms |

### Interpretación

El escenario Stress presentó la mayor latencia promedio. Aunque el p95 y el p99 cumplen los SLO, el incremento frente a Baseline y Load evidencia una degradación progresiva bajo carga alta.

Esto puede estar relacionado con:

* Mayor presión sobre el servidor embebido Tomcat.
* Mayor concurrencia sobre la lógica de registro.
* Operaciones más frecuentes sobre la base H2.
* Saturación parcial de CPU, memoria o threads.
* Mayor costo de validación de duplicados.

### Impacto

La latencia aún se encuentra dentro de los límites aceptados, pero la tendencia muestra que el sistema podría degradarse si la carga continúa aumentando o si se ejecuta en un ambiente con menos recursos.

### Propuesta de mejora

* Monitorear CPU, memoria, threads y garbage collection durante el Stress Test.
* Revisar la configuración de Tomcat embebido.
* Evaluar límites de concurrencia.
* Optimizar la lógica de validación de duplicados.
* Comparar los resultados locales con un ambiente controlado más cercano a producción.

## Cuello de botella 3 – Falta de observabilidad de infraestructura

### Evidencia

Los resultados de k6 entregan métricas del cliente de carga y del comportamiento HTTP, pero no incluyen métricas internas del servidor.

No se cuenta con información directa de:

* CPU.
* Memoria.
* Threads activos.
* Garbage collection.
* Conexiones.
* Uso interno de H2.
* Logs detallados por solicitud.

### Interpretación

Sin métricas de infraestructura no es posible confirmar con precisión si la degradación observada en Stress se debe a CPU, memoria, base de datos, threads o lógica de negocio.

### Impacto

El diagnóstico queda limitado a una inferencia basada en métricas externas. Esto reduce la capacidad de identificar la causa raíz del comportamiento observado.

### Propuesta de mejora

* Activar Spring Boot Actuator.
* Monitorear CPU y memoria durante los escenarios.
* Usar VisualVM o JConsole durante Stress Test.
* Agregar logs para respuestas diferentes de `VALID`.
* Correlacionar tiempos de k6 con logs del backend.
* Medir uso de threads del servidor durante escenarios de alta carga.

## Cuello de botella 4 – Dependencia de H2 para pruebas locales

### Evidencia

El sistema fue probado localmente usando base de datos H2. Aunque H2 permite ejecutar pruebas de forma rápida, no representa completamente el comportamiento de una base de datos productiva.

### Interpretación

H2 puede responder de forma muy rápida en memoria, pero también puede comportarse distinto frente a concurrencia alta, bloqueos, índices o validaciones de unicidad.

### Impacto

Los resultados son válidos para el ambiente académico local, pero no deben generalizarse directamente a un ambiente productivo sin pruebas adicionales.

### Propuesta de mejora

* Ejecutar pruebas futuras usando una base de datos más cercana al ambiente real.
* Comparar resultados H2 contra PostgreSQL, MySQL u otra base transaccional.
* Revisar índices y restricciones de unicidad.
* Medir tiempos de escritura y lectura bajo concurrencia.

## Conclusión

El sistema presenta buen comportamiento general en la mayoría de escenarios. Los SLO de latencia y error HTTP se cumplen en todas las pruebas.

El principal cuello de botella identificado se encuentra en el escenario Stress, donde se observa degradación funcional mediante la métrica `register_failed`. Esto indica que el sistema debe fortalecer el manejo de datos únicos, concurrencia y validación funcional bajo cargas elevadas.

También se recomienda mejorar la observabilidad del backend para correlacionar los resultados de k6 con métricas reales de infraestructura.
