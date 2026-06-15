# Integración CI con GitHub Actions

## Objetivo

Esta página documenta la propuesta de integración continua para ejecutar una prueba de regresión de rendimiento usando k6 dentro de GitHub Actions.

El objetivo no es ejecutar todos los escenarios de carga en cada commit, ya que pruebas como Stress, Spike o Soak pueden consumir más tiempo y recursos. Para CI/CD se propone ejecutar un escenario corto de regresión que permita detectar degradaciones tempranas en el rendimiento del endpoint `/register`.

## Justificación

Las pruebas de rendimiento pueden integrarse al pipeline de CI/CD para validar que los cambios realizados en el código no afecten negativamente el comportamiento del sistema.

En este proyecto, el escenario recomendado para CI es:

```text
Regression Test
```

Este escenario es adecuado porque:

* Tiene una duración controlada.
* Permite validar el endpoint después de cada cambio.
* Evalúa latencia, errores HTTP y checks funcionales.
* Es más liviano que Stress, Spike o Soak.
* Sirve como punto de comparación para futuras versiones.

## Archivo del workflow

El archivo del pipeline debe ubicarse en:

```text
.github/workflows/performance-regression.yml
```

## Workflow propuesto

```yaml
name: Performance Regression Test

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

jobs:
  performance-regression:
    runs-on: ubuntu-latest

    defaults:
      run:
        working-directory: registraduria

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Java 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Build application
        run: mvn clean package -Dmaven.test.skip=true

      - name: Start Spring Boot application
        run: |
          nohup mvn spring-boot:run -Dmaven.test.skip=true > app.log 2>&1 &
          sleep 20

      - name: Verify application is running
        run: |
          curl -X POST "http://localhost:8080/register" \
            -H "Content-Type: application/json" \
            -d '{"name":"CI Test","id":999001,"age":30,"gender":"MALE","alive":true}'

      - name: Setup k6
        uses: grafana/setup-k6-action@v1

      - name: Run k6 regression test
        working-directory: .
        run: |
          k6 run perf/scripts/register_person_k6.js \
            --env BASE_URL=http://localhost:8080 \
            --env SCENARIO=regression \
            --env RUN_ID=90 \
            --summary-export=perf/results/ci-regression-summary.json

      - name: Upload k6 summary
        uses: actions/upload-artifact@v4
        with:
          name: k6-regression-summary
          path: perf/results/ci-regression-summary.json
```

## Explicación del workflow

| Paso                          | Descripción                                           |
| ----------------------------- | ----------------------------------------------------- |
| Checkout repository           | Descarga el código fuente del repositorio             |
| Setup Java 17                 | Configura el JDK necesario para ejecutar Spring Boot  |
| Build application             | Compila la aplicación usando Maven                    |
| Start Spring Boot application | Levanta el servicio REST en el puerto 8080            |
| Verify application is running | Valida que el endpoint `/register` responda           |
| Setup k6                      | Instala k6 en el runner de GitHub Actions             |
| Run k6 regression test        | Ejecuta el escenario de regresión de rendimiento      |
| Upload k6 summary             | Publica el resultado JSON como artefacto del pipeline |

## Escenario ejecutado en CI

El pipeline ejecuta únicamente el escenario:

```text
regression
```

Comando usado por el workflow:

```bash
k6 run perf/scripts/register_person_k6.js \
  --env BASE_URL=http://localhost:8080 \
  --env SCENARIO=regression \
  --env RUN_ID=90 \
  --summary-export=perf/results/ci-regression-summary.json
```

## Métricas validadas

El script de k6 valida los SLO definidos mediante thresholds:

```javascript
thresholds: {
  http_req_failed: ['rate<0.01'],
  'http_req_duration{status:200}': ['p(95)<300', 'p(99)<800'],
  register_failed: ['rate<0.01'],
}
```

Por lo tanto, el pipeline puede fallar si:

* La tasa de errores HTTP supera el 1 %.
* El p95 supera 300 ms.
* El p99 supera 800 ms.
* Las validaciones funcionales fallidas superan el 1 %.

## Evidencias esperadas

Al ejecutar el pipeline en GitHub Actions se deben generar las siguientes evidencias:

```text
evidencias/10_github_actions_workflow.png
evidencias/11_github_actions_success.png
evidencias/12_github_actions_artifact.png
```

## Comandos para preparar el archivo localmente

Desde la raíz del repositorio:

```powershell
mkdir .github
mkdir .github\workflows
notepad .github\workflows\performance-regression.yml
```

Después de guardar el archivo:

```powershell
git status
git add .github/workflows/performance-regression.yml
git commit -m "Add performance regression workflow with k6"
git push
```

## Validación en GitHub

Después del `git push`, GitHub Actions ejecutará automáticamente el workflow.

La ejecución se revisa desde:

```text
Repositorio > Actions > Performance Regression Test
```

## Conclusión

La integración de k6 con GitHub Actions permite automatizar una prueba de regresión de rendimiento. Esto ayuda a detectar degradaciones de latencia, errores HTTP o fallos funcionales después de cambios en el código.

Para este proyecto se ejecuta únicamente el escenario `regression`, ya que es más adecuado para CI/CD que pruebas extensas como Stress, Spike o Soak.
