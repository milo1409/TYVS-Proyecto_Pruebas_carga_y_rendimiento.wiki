# Propuestas de mejora

## Objetivo

Esta sección presenta propuestas de mejora con base en los resultados obtenidos durante las pruebas de rendimiento y carga. Las recomendaciones se enfocan en fortalecer la estabilidad, la correctitud funcional, la observabilidad y la reproducibilidad del proyecto.

## Mejora 1 – Fortalecer la generación de identificadores únicos

### Situación observada

Durante las ejecuciones iniciales se presentaron respuestas `DUPLICATED` y posteriormente respuestas `400 Bad Request` cuando se intentó generar identificadores demasiado grandes.

### Propuesta

Implementar una estrategia controlada para generar identificadores únicos en las pruebas de rendimiento.

La estrategia debe considerar:

* Escenario ejecutado.
* Número de ejecución.
* Usuario virtual.
* Iteración.
* Rango máximo permitido por el backend.

### Beneficio esperado

Esta mejora evita colisiones de datos y reduce la posibilidad de que las pruebas fallen por errores en los datos de entrada en lugar de fallos reales de rendimiento.

---

## Mejora 2 – Aislar los datos por escenario

### Situación observada

El endpoint `/register` depende del identificador de la persona. Si los mismos datos se reutilizan entre escenarios, el sistema puede responder `DUPLICATED`.

### Propuesta

Separar los datos utilizados por cada escenario de prueba.

Opciones recomendadas:

* Usar un `RUN_ID` diferente por ejecución.
* Usar rangos de identificadores por escenario.
* Reiniciar la base H2 antes de escenarios críticos.
* Usar datasets separados para Baseline, Load, Stress, Spike, Soak y Regression.

### Beneficio esperado

El aislamiento de datos mejora la confiabilidad de los resultados y permite que cada escenario mida el comportamiento del sistema bajo carga sin contaminación por ejecuciones anteriores.

---

## Mejora 3 – Mejorar el manejo funcional de duplicados

### Situación observada

El sistema puede responder HTTP 200 aunque el resultado funcional sea `DUPLICATED`.

### Propuesta

Ajustar el manejo de respuestas del backend para diferenciar claramente los casos funcionales.

Ejemplos:

| Caso               | Código sugerido | Respuesta                   |
| ------------------ | --------------: | --------------------------- |
| Registro válido    |       200 o 201 | `VALID`                     |
| Registro duplicado |             409 | `DUPLICATED`                |
| Datos inválidos    |             400 | `INVALID`                   |
| Error interno      |             500 | Mensaje de error controlado |

### Beneficio esperado

El uso de códigos HTTP más específicos facilita el análisis de rendimiento, mejora la trazabilidad de errores y permite que k6 diferencie mejor entre errores técnicos y respuestas funcionales esperadas.

---

## Mejora 4 – Incorporar observabilidad del backend

### Situación observada

Los resultados actuales se basan principalmente en métricas externas generadas por k6. No se cuenta con métricas internas del servidor.

### Propuesta

Agregar herramientas de observabilidad para monitorear el comportamiento interno durante las pruebas.

Opciones recomendadas:

* Spring Boot Actuator.
* VisualVM.
* JConsole.
* Logs estructurados.
* Métricas de CPU y memoria.
* Métricas de threads.
* Métricas de garbage collection.
* Métricas de acceso a base de datos.

### Beneficio esperado

La observabilidad permite correlacionar el aumento de latencia o fallos funcionales con posibles causas internas, como saturación de CPU, memoria, bloqueo de threads o problemas de persistencia.

---

## Mejora 5 – Ejecutar pruebas en un ambiente más cercano a producción

### Situación observada

Las pruebas fueron ejecutadas localmente usando Spring Boot y H2. Este ambiente es válido para el contexto académico, pero no representa completamente un ambiente productivo.

### Propuesta

Ejecutar pruebas futuras en un ambiente más controlado y similar a producción.

Opciones:

* Contenedor Docker para el servicio.
* Base de datos externa.
* Recursos limitados y medibles.
* Configuración fija de CPU y memoria.
* Red controlada.
* Monitoreo de infraestructura.

### Beneficio esperado

Esto permitiría obtener resultados más representativos y comparables, especialmente en escenarios Stress y Soak.

---

## Mejora 6 – Integrar pruebas de rendimiento en CI/CD

### Situación observada

Las pruebas se ejecutaron manualmente desde consola. Aunque esto cumple el criterio de reproducibilidad, puede mejorarse mediante automatización.

### Propuesta

Agregar una ejecución controlada de k6 dentro de GitHub Actions.

La prueba recomendada para CI/CD sería una versión corta de Regression Test, ya que permite detectar degradaciones sin ejecutar escenarios largos.

Ejemplo de flujo:

```yaml
name: Performance Regression Test

on:
  push:
    branches: [ main ]

jobs:
  performance-test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup k6
        uses: grafana/setup-k6-action@v1

      - name: Run k6 regression test
        run: |
          k6 run perf/scripts/register_person_k6.js \
            --env BASE_URL=http://localhost:8080 \
            --env SCENARIO=regression
```

### Beneficio esperado

La integración con CI/CD permite detectar cambios que afecten el rendimiento antes de que lleguen a ambientes superiores.

---

## Mejora 7 – Ajustar thresholds por escenario

### Situación observada

Actualmente los SLO son generales para todos los escenarios. Sin embargo, algunos escenarios como Stress pueden requerir criterios de evaluación diferenciados.

### Propuesta

Definir thresholds específicos según el objetivo del escenario.

Ejemplo:

| Escenario  | Threshold sugerido                                       |
| ---------- | -------------------------------------------------------- |
| Baseline   | p95 < 100 ms                                             |
| Load       | p95 < 300 ms                                             |
| Stress     | p95 < 500 ms y análisis funcional separado               |
| Spike      | p95 < 800 ms                                             |
| Soak       | error rate < 1 % durante toda la ejecución               |
| Regression | p95 no debe aumentar más del 20 % frente a la línea base |

### Beneficio esperado

Los criterios por escenario permiten una evaluación más precisa y evitan interpretar todos los escenarios con el mismo nivel de exigencia.

## Conclusión

Las mejoras propuestas buscan fortalecer la calidad de las pruebas y del sistema evaluado. El principal foco de mejora está en la correctitud funcional bajo alta concurrencia, la gestión de datos únicos, la observabilidad y la automatización de pruebas de regresión de rendimiento.
