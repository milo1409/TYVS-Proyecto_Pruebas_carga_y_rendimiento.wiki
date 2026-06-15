# Reflexión técnica

## Introducción

Las pruebas de carga y rendimiento permiten evaluar una dimensión del sistema que no se observa completamente en las pruebas unitarias o de integración. Mientras las pruebas funcionales verifican que una operación produzca el resultado esperado, las pruebas de rendimiento permiten analizar cómo se comporta el sistema cuando aumenta la concurrencia, el volumen de solicitudes o la duración de la ejecución.

En este proyecto se evaluó el endpoint:

```http id="hotb7w"
POST /register
```

El análisis se realizó utilizando k6 y escenarios progresivos de carga.

## Aprendizajes principales

## 1. La disponibilidad HTTP no garantiza correctitud funcional

Uno de los principales aprendizajes fue que el endpoint puede responder HTTP 200 y aun así no cumplir la validación funcional esperada.

Por esta razón, no basta con medir únicamente:

```text id="rseajw"
http_req_failed
```

También es necesario validar el contenido de la respuesta mediante checks funcionales, por ejemplo:

```text id="8gsm16"
status 200
body VALID
```

Esto permitió identificar casos donde el sistema estaba disponible, pero respondía con resultados funcionales no esperados, como `DUPLICATED`.

## 2. Los datos de prueba son críticos en pruebas de carga

Durante la ejecución se identificó que la reutilización de identificadores generaba respuestas duplicadas. También se observó que una estrategia incorrecta para generar IDs podía producir valores fuera del rango aceptado por el backend, causando respuestas `400 Bad Request`.

Esto demuestra que en pruebas de rendimiento no solo importa la cantidad de usuarios virtuales o la duración del escenario. También es fundamental controlar la calidad y unicidad de los datos enviados.

## 3. Los percentiles son más útiles que el promedio

El promedio de latencia permite tener una visión general, pero puede ocultar comportamientos extremos. Por eso se analizaron los percentiles p95 y p99.

El p95 permitió observar cómo respondió la mayoría de solicitudes, mientras que el p99 permitió revisar los casos más lentos. Esta información fue clave para validar los SLO definidos.

## 4. El escenario Stress evidenció el mayor riesgo

El escenario Stress fue el más relevante para identificar riesgos. Aunque los SLO de latencia se mantuvieron dentro de los valores definidos, la métrica funcional `register_failed` aumentó significativamente.

Esto muestra que el sistema puede conservar tiempos aceptables, pero presentar degradación funcional bajo alta concurrencia.

## 5. La observabilidad es necesaria para confirmar causas raíz

k6 permite observar el comportamiento desde el punto de vista del cliente de carga, pero no muestra directamente qué sucede dentro del servidor.

Para confirmar causas raíz se requiere complementar las pruebas con métricas internas como:

* CPU.
* Memoria.
* Threads.
* Garbage collection.
* Logs del backend.
* Métricas de base de datos.

Sin estas métricas, el diagnóstico se basa en inferencias.

## Relación con otros tipos de pruebas

Este proyecto complementa las fases anteriores del curso:

| Tipo de prueba         | Enfoque                                                  |
| ---------------------- | -------------------------------------------------------- |
| Pruebas unitarias      | Validan lógica interna de forma aislada                  |
| Pruebas de integración | Validan colaboración entre capas                         |
| Pruebas de rendimiento | Validan comportamiento bajo carga y condiciones extremas |

Las pruebas de rendimiento agregan una dimensión temporal y de resiliencia que no puede evaluarse completamente con pruebas unitarias o de integración.

## Conclusión técnica

El sistema evaluado presentó un comportamiento positivo en la mayoría de escenarios. Los SLO de latencia y error HTTP se cumplieron en todos los casos. Sin embargo, el escenario Stress evidenció una degradación funcional que debe ser analizada con mayor detalle.

El principal aprendizaje técnico es que una prueba de rendimiento debe evaluar tanto la rapidez del sistema como la calidad funcional de sus respuestas. Un servicio rápido pero funcionalmente incorrecto no puede considerarse estable.

Como mejora futura, se recomienda fortalecer la generación de datos únicos, mejorar la observabilidad del backend, ejecutar pruebas en ambientes más cercanos a producción e integrar una prueba de regresión de rendimiento en el flujo de CI/CD.
