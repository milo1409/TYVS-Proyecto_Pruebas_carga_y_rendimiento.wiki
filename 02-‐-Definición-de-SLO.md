# Definición de SLO

## Objetivo

Los objetivos de nivel de servicio —SLO, Service Level Objectives— permiten establecer criterios medibles para determinar si el sistema cumple con el comportamiento esperado desde el punto de vista de rendimiento, estabilidad y disponibilidad.

En este proyecto los SLO se definen sobre el endpoint:

```http
POST /register
```

Este endpoint representa una operación REST transaccional. Por lo tanto, se espera que responda en tiempos bajos, con baja tasa de error y con validaciones funcionales correctas.

## SLO definidos

| SLO                  | Valor esperado | Métrica k6 asociada       | Justificación técnica                                                                            |
| -------------------- | -------------: | ------------------------- | ------------------------------------------------------------------------------------------------ |
| Latencia p95         |       < 300 ms | `http_req_duration p(95)` | El 95 % de las solicitudes debe responder en un tiempo aceptable para una operación REST simple. |
| Latencia p99         |       < 800 ms | `http_req_duration p(99)` | Las solicitudes más lentas no deben afectar gravemente la percepción de estabilidad.             |
| Tasa de errores HTTP |          < 1 % | `http_req_failed`         | El sistema debe evitar errores HTTP bajo condiciones normales y exigentes de carga.              |
| Fallos funcionales   |          < 1 % | `register_failed`         | Las respuestas deben cumplir la validación esperada, por ejemplo `status 200` y cuerpo `VALID`.  |

## Justificación

El endpoint `/register` ejecuta una operación de registro sencilla. No corresponde a un proceso analítico, masivo ni de larga duración. Por esta razón, se espera que la mayoría de solicitudes responda por debajo de 300 ms.

El percentil 95 se utiliza porque permite analizar la experiencia de la mayoría de usuarios y evita depender únicamente del promedio. El promedio puede ocultar valores atípicos, mientras que p95 evidencia si una parte relevante de las solicitudes empieza a degradarse.

El percentil 99 se usa para controlar los casos más lentos. Aunque pueden existir solicitudes puntualmente más demoradas, estas no deben superar valores que indiquen saturación o degradación severa.

La tasa de errores HTTP menor al 1 % permite validar que el sistema no solo sea rápido, sino también estable. Una prueba con tiempos bajos, pero con errores frecuentes, no representa un comportamiento aceptable.

Finalmente, se incluye una métrica funcional personalizada llamada `register_failed`, ya que el endpoint puede responder HTTP 200 pero retornar una respuesta no esperada, como `DUPLICATED`. Esto permite diferenciar disponibilidad técnica de comportamiento funcional correcto.

## Implementación en k6

Los SLO se implementan mediante thresholds en el script `perf/scripts/register_person_k6.js`:

```javascript
thresholds: {
  http_req_failed: ['rate<0.01'],
  'http_req_duration{status:200}': ['p(95)<300', 'p(99)<800'],
  register_failed: ['rate<0.01'],
}
```

## Criterio de evaluación

Un escenario se considera satisfactorio cuando cumple los thresholds definidos. Si alguno falla, se debe revisar la métrica afectada y analizar la causa probable.

---
