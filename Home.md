# Introducción y arquitectura del sistema

## Introducción

Este proyecto corresponde a la fase de pruebas de carga y rendimiento del proyecto integrador. El propósito es evaluar el comportamiento de un servicio REST bajo diferentes condiciones de carga utilizando k6.

El análisis no se limita a ejecutar solicitudes contra un endpoint. También incluye la definición de objetivos de nivel de servicio —SLO—, la interpretación de métricas, la comparación entre escenarios, la identificación de cuellos de botella, el registro de defectos de rendimiento y la propuesta de mejoras técnicas.

## Servicio evaluado

El servicio evaluado corresponde al endpoint:

```http
POST /register
```

Este endpoint permite registrar una persona en el sistema de registraduría.

Ejemplo de entrada:

```json
{
  "name": "Ana",
  "id": 100,
  "age": 30,
  "gender": "FEMALE",
  "alive": true
}
```

Respuesta esperada:

```text
VALID
```

## Arquitectura general

El sistema está implementado como una aplicación REST desarrollada en Spring Boot. La aplicación recibe solicitudes HTTP, procesa la información de la persona enviada en formato JSON y retorna una respuesta de acuerdo con las reglas de negocio implementadas.

La arquitectura puede describirse en las siguientes capas:

| Capa              | Responsabilidad                                       |
| ----------------- | ----------------------------------------------------- |
| Cliente de prueba | k6 genera usuarios virtuales y solicitudes HTTP       |
| Controlador REST  | Recibe las peticiones `POST /register`                |
| Lógica de negocio | Evalúa las reglas de registro                         |
| Persistencia      | Almacena o valida registros usando base en memoria H2 |
| Resultados        | k6 genera métricas y archivos JSON de salida          |

## Flujo evaluado

```text
k6
 |
 | POST /register
 v
Spring Boot REST Controller
 |
 v
Caso de uso de registro
 |
 v
Repositorio / H2
 |
 v
Respuesta VALID, DUPLICATED o error HTTP
```

## Herramientas utilizadas

* Java 17.
* Spring Boot 2.7.18.
* Maven.
* k6.
* H2.
* GitHub.
* GitHub Wiki.
* PowerShell.

## Alcance de las pruebas

Las pruebas se enfocan en evaluar el comportamiento del endpoint `/register` bajo los siguientes escenarios:

* Baseline Test.
* Load Test.
* Stress Test.
* Spike Test.
* Soak Test.
* Regression Test.

## Evidencias asociadas

* `evidencias/01_1_servicio_ejecucion.png`
* `evidencias/01_servicio_ejecucion.png`
* `evidencias/02_curl_endpoint_register.png`
* `evidencias/03_k6_baseline.png`
* `evidencias/04_k6_load.png`
* `evidencias/05_k6_stress.png`
* `evidencias/06_k6_spike.png`
* `evidencias/07_k6_soak.png`
* `evidencias/08_k6_regression.png`
* `evidencias/09_resultados_perf_results_p99.png`
* `evidencias/09_resultados_perf_results.png`

---

![01_1_servicio_ejecucion](https://raw.githubusercontent.com/milo1409/TYVS-Proyecto_Pruebas_carga_y_rendimiento/master/evidencias/01_1_servicio_ejecucion.png)

![01_servicio_ejecucion](https://raw.githubusercontent.com/milo1409/TYVS-Proyecto_Pruebas_carga_y_rendimiento/master/evidencias/01_servicio_ejecucion.png)

![02_curl_endpoint_register](https://raw.githubusercontent.com/milo1409/TYVS-Proyecto_Pruebas_carga_y_rendimiento/master/evidencias/02_curl_endpoint_register.png)

![03_k6_baseline](https://raw.githubusercontent.com/milo1409/TYVS-Proyecto_Pruebas_carga_y_rendimiento/master/evidencias/03_k6_baseline.png)

![04_k6_load](https://raw.githubusercontent.com/milo1409/TYVS-Proyecto_Pruebas_carga_y_rendimiento/master/evidencias/04_k6_load.png)

![05_k6_stress](https://raw.githubusercontent.com/milo1409/TYVS-Proyecto_Pruebas_carga_y_rendimiento/master/evidencias/05_k6_stress.png)

![06_k6_spike](https://raw.githubusercontent.com/milo1409/TYVS-Proyecto_Pruebas_carga_y_rendimiento/master/evidencias/06_k6_spike.png)

![07_k6_soak](https://raw.githubusercontent.com/milo1409/TYVS-Proyecto_Pruebas_carga_y_rendimiento/master/evidencias/07_k6_soak.png)

![08_k6_regression](https://raw.githubusercontent.com/milo1409/TYVS-Proyecto_Pruebas_carga_y_rendimiento/master/evidencias/08_k6_regression.png)

![09_resultados_perf_results_p99](https://raw.githubusercontent.com/milo1409/TYVS-Proyecto_Pruebas_carga_y_rendimiento/master/evidencias/09_resultados_perf_results_p99.png)

![09_resultados_perf_results](https://raw.githubusercontent.com/milo1409/TYVS-Proyecto_Pruebas_carga_y_rendimiento/master/evidencias/09_resultados_perf_results.png)

![10_github_actions_workflow_created](https://raw.githubusercontent.com/milo1409/TYVS-Proyecto_Pruebas_carga_y_rendimiento/master/evidencias/10_github_actions_workflow_created.png)

![11_github_actions_push_execution](https://raw.githubusercontent.com/milo1409/TYVS-Proyecto_Pruebas_carga_y_rendimiento/master/evidencias/11_github_actions_push_execution.png)

![12_jmeter_test_plan](https://raw.githubusercontent.com/milo1409/TYVS-Proyecto_Pruebas_carga_y_rendimiento/master/evidencias/12_jmeter_test_plan.png)