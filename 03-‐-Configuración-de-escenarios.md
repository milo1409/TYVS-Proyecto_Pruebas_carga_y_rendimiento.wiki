# Configuración de escenarios

## Objetivo

Los escenarios de rendimiento se diseñaron de forma progresiva para observar el comportamiento del sistema desde una carga mínima hasta condiciones de carga sostenida, picos repentinos y regresión.

## Escenarios implementados

| Escenario  | Objetivo                              | Configuración                      |
| ---------- | ------------------------------------- | ---------------------------------- |
| Baseline   | Medir comportamiento base             | 1 VU durante 30 segundos           |
| Load       | Evaluar carga esperada                | Incremento progresivo hasta 20 VUs |
| Stress     | Evaluar degradación bajo alta carga   | Incremento progresivo hasta 80 VUs |
| Spike      | Evaluar respuesta ante pico repentino | Pico rápido hasta 100 VUs          |
| Soak       | Evaluar estabilidad sostenida         | 10 VUs durante 10 minutos           |
| Regression | Comparar ejecución controlada         | 10 VUs durante 1 minuto            |

## Baseline Test

El Baseline Test permite conocer el comportamiento base del endpoint con carga mínima. Este escenario sirve como punto de comparación para los demás escenarios.

```powershell
k6 run perf/scripts/register_person_k6.js --env BASE_URL=http://localhost:8080 --env SCENARIO=baseline --env RUN_ID=20 --summary-export=perf/results/baseline-summary.json
```

## Load Test

El Load Test simula una carga esperada para evaluar si el sistema mantiene estabilidad bajo concurrencia moderada.

```powershell
k6 run perf/scripts/register_person_k6.js --env BASE_URL=http://localhost:8080 --env SCENARIO=load --env RUN_ID=21 --summary-export=perf/results/load-summary.json
```

## Stress Test

El Stress Test incrementa la carga por encima de lo esperado con el objetivo de identificar degradación o límites del sistema.

```powershell
k6 run perf/scripts/register_person_k6.js --env BASE_URL=http://localhost:8080 --env SCENARIO=stress --env RUN_ID=22 --summary-export=perf/results/stress-summary.json
```

## Spike Test

El Spike Test evalúa la capacidad del sistema para responder ante aumentos bruscos de usuarios virtuales.

```powershell
k6 run perf/scripts/register_person_k6.js --env BASE_URL=http://localhost:8080 --env SCENARIO=spike --env RUN_ID=23 --summary-export=perf/results/spike-summary.json
```

## Soak Test

El Soak Test evalúa la estabilidad del sistema durante una carga sostenida. Para el contexto académico se ajustó a una duración controlada de 3 minutos.

```powershell
k6 run perf/scripts/register_person_k6.js --env BASE_URL=http://localhost:8080 --env SCENARIO=soak --env RUN_ID=24 --summary-export=perf/results/soak-summary.json
```

## Regression Test

El Regression Test permite contar con una ejecución controlada que puede compararse contra futuras versiones del sistema.

```powershell
k6 run perf/scripts/register_person_k6.js --env BASE_URL=http://localhost:8080 --env SCENARIO=regression --env RUN_ID=25 --summary-export=perf/results/regression-summary.json
```

## Justificación de la progresión

La progresión de escenarios permite observar el comportamiento del sistema bajo diferentes condiciones:

* Carga mínima.
* Carga esperada.
* Alta concurrencia.
* Picos repentinos.
* Carga sostenida.
* Ejecución controlada para comparación.

Esta estrategia permite identificar no solo si el endpoint responde, sino cómo cambia su comportamiento a medida que aumenta la presión sobre el sistema.
