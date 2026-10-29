# El pipeline

El pipeline tiene dos workflows principales y uno de métricas:

```mermaid
flowchart LR
    pr["Push a una rama<br/>o Pull Request"] --> ci
    main["Push a main<br/>o tag vX.Y.Z"] --> ci
    subgraph ci["ci.yml"]
        direction TB
        build["build-pruebas"]
        sast["sast (CodeQL)"]
        sca["sca (Trivy fs)"]
        sec["secretos (Gitleaks)"]
        img["imagen (Trivy image)"]
        build --> img
    end
    ci -->|"solo main o tag"| pub["publicar en GHCR<br/>SBOM + firma"]
    pub --> dep["desplegar en el runner<br/>firma + humo + SLO"]
    dep -->|"si falla"| rb["reversión automática"]
```

- **`ci.yml`** corre en cada push a una rama distinta de `main`, en cada Pull Request hacia `main` y a mano (`workflow_dispatch`).
- **`cd.yml`** corre en cada push a `main` y en cada tag `vX.Y.Z`. Su primer job llama a `ci.yml` completo (`workflow_call`), así que **ningún cambio se publica sin pasar los cinco controles otra vez**, aunque ya los hubiera pasado en el Pull Request. También tiene un disparador manual (`workflow_dispatch`) para la reversión.
- **`dora.yml`** corre cada lunes o a mano y calcula las métricas DORA desde el historial de `cd.yml`.

## Los jobs de `ci.yml`, explicados

Los cinco jobs son independientes (salvo *Imagen*, que espera al build) para que cada uno aparezca como un check separado y pueda ser obligatorio en el ruleset. Si estuvieran todos en un job, un fallo de seguridad y un fallo de compilación se verían igual.

| Job | Qué hace, en mis palabras | Umbral que lo hace fallar | Artefacto |
|---|---|---|---|
| **Build, pruebas, cobertura y arquitectura** | Compila con Java 21, ejecuta primero solo `ArquitecturaTest` (para que una violación de arquitectura se vea como un paso propio y no se pierda entre las demás pruebas) y luego `mvn verify`: pruebas unitarias, pruebas de integración contra un PostgreSQL real con Testcontainers y el chequeo de JaCoCo. Escribe la cobertura del dominio en el resumen de la ejecución. | No compila, falla una prueba, falla una regla de ArchUnit o la cobertura de líneas del paquete `dominio` es menor que **80 %**. | `reportes-pruebas` (surefire, failsafe y JaCoCo) |
| **SAST (CodeQL)** | Analiza el código fuente propio sin ejecutarlo, buscando patrones inseguros (inyección, CSRF desactivado, deserialización…). El análisis lo hace CodeQL; el umbral lo aplica `scripts/umbral-sast.sh` leyendo el SARIF y descontando las excepciones registradas. | Un hallazgo con severidad de seguridad **≥ 7.0** que no esté en `.github/codeql/excepciones-sast.txt` con su registro en `docs/seguridad.md`. | `reporte-sast` (SARIF) |
| **SCA (dependencias con Trivy)** | Descarga las dependencias con Maven y le pasa a Trivy el `pom.xml` y la caché `~/.m2` para que identifique cada librería y versión, incluidas las transitivas, y las compare con la base de CVE. | Una vulnerabilidad **HIGH o CRITICAL con corrección disponible**. | `reporte-sca` |
| **Secretos (Gitleaks)** | Descarga el repositorio con **todo el historial** (`fetch-depth: 0`) y Gitleaks busca llaves, tokens y contraseñas en cada commit, no solo en los archivos actuales. | **Un** secreto en cualquier commit. | `reporte-secretos` |
| **Imagen Docker y escaneo (Trivy)** | Valida `docker-compose.yml`, construye la imagen con el `Dockerfile` multi-etapa y la escanea: paquetes de Ubuntu y librerías dentro de `app.jar`. Genera además el SBOM CycloneDX. | Una vulnerabilidad **CRITICAL con corrección disponible**. | `reporte-imagen` (reporte de Trivy y SBOM) |

Los artefactos de una ejecución en verde del Pull Request [#4](https://github.com/Majo7-613/DYAS-DevSecOps/pull/4) ([ejecución 40596480170](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40596480170)): `reportes-pruebas` (330 KB), `reporte-sast` (72 KB), `reporte-imagen` (84 KB), `reporte-sca` (6 KB) y `reporte-secretos`.

| Check del PR #4 | Resultado |
|---|---|
| [Build, pruebas, cobertura y arquitectura](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40596480170/job/122513570094) | ✅ |
| [SAST (CodeQL)](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40596480170/job/122513569344) | ✅ |
| [SCA (dependencias con Trivy)](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40596480170/job/122513569988) | ✅ |
| [Secretos (Gitleaks)](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40596480170/job/122513569940) | ✅ |
| [Imagen Docker y escaneo (Trivy)](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40596480170/job/122514080218) | ✅ |

## Los jobs de `cd.yml`

| Job | Dónde corre | Qué hace | Permisos |
|---|---|---|---|
| **CI** | GitHub (`ubuntu-latest`) | Los cinco jobs de arriba. | `contents: read`, `security-events: write`, `actions: read` |
| **Publicar la imagen en GHCR** | GitHub (`ubuntu-latest`) | Calcula las etiquetas (versión del `pom.xml` o del tag, y `sha-<commit>`), construye, vuelve a escanear **la misma imagen que va a publicar**, genera el SBOM, publica las dos etiquetas, firma el *digest* con cosign sin llaves y adjunta el SBOM como atestación firmada. | Único job con `packages: write` e `id-token: write` |
| **Desplegar y verificar** | Runner autohospedado `[self-hosted, linux, dyas]`, environment `produccion` | Verifica la firma, despliega **por digest** con Docker Compose, ejecuta la prueba de humo y la prueba de carga del SLO. Si algo falla, ejecuta la reversión automática y el job queda en rojo. | `contents: read`, `packages: read` |
| **Reversión manual** | Runner autohospedado | Con *Run workflow* y un tag: valida el texto del tag, verifica la firma de esa imagen y la vuelve a desplegar con la prueba de humo. | `contents: read`, `packages: read` |

`concurrency: despliegue-produccion` con `cancel-in-progress: false` garantiza que nunca hay dos despliegues a la vez. Lo vi funcionar: al fusionar #4, #10 y #11 seguidos, el CD de #10 quedó **cancelado** porque el de #11 lo reemplazó en la cola ([ejecución 40599208794](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40599208794)), y se desplegó directamente el estado más reciente de `main`.

## Umbrales

| Etapa | Detiene el pipeline cuando… | Dónde vive el umbral |
|---|---|---|
| Construcción | No compila. | `pom.xml` |
| Reglas de arquitectura | Se viola una de las 5 reglas de `ArquitecturaTest`. | `src/test/java/.../ArquitecturaTest.java` |
| Pruebas unitarias | Falla una prueba o la cobertura de líneas de `dominio` es < 80 % (el enunciado exige 70 %). | `pom.xml` → `jacoco.cobertura.dominio` |
| Pruebas de integración | Falla una prueba. | `ReservasApiIT.java` |
| SAST | Hallazgo ≥ 7.0 sin tratar. | `scripts/umbral-sast.sh` |
| SCA | HIGH o CRITICAL con corrección. | `scripts/sca.sh` |
| Secretos | Un secreto en cualquier commit. | `scripts/secretos.sh` |
| Imagen | CRITICAL con corrección. | `scripts/escaneo-imagen.sh` |
| Firma | La imagen no la firmó `cd.yml` de este repositorio desde `main` o un tag. | `scripts/verificar-firma.sh` |
| Despliegue | El contenedor no queda sano, falla la prueba de humo, p95 ≥ 500 ms o errores ≥ 1 %. | `scripts/deploy.sh`, `scripts/smoke-test.sh`, `perf/slo.js` |

Todos los umbrales están en archivos versionados del repositorio, no en la configuración de GitHub: el resultado es el mismo en mi máquina y en el pipeline, y cualquier intento de relajarlos aparece en el diff de un Pull Request.

## Protección de `main`

Ruleset **`proteger-main`** (*Settings → Rules → Rulesets*), estado **Active**, aplicado a la rama por defecto:

| Regla | Configuración |
|---|---|
| Require a pull request before merging | **1** aprobación requerida; las aprobaciones se descartan si llega un push nuevo |
| Require status checks to pass | `Build, pruebas, cobertura y arquitectura`, `SAST (CodeQL)`, `SCA (dependencias con Trivy)`, `Secretos (Gitleaks)`, `Imagen Docker y escaneo (Trivy)` |
| Block force pushes | Activo |
| Restrict deletions | Activo |
| Bypass | Rol *Repository admin*, solo en modo **Pull request** |

**Por qué hay un bypass:** soy la única integrante, y GitHub no permite aprobar un Pull Request propio. Sin bypass, ningún cambio podría llegar a `main`. Lo configuré en modo *pull request*: puedo fusionar un PR sin la aprobación de otra persona, pero el bypass no sirve para hacer push directo a `main`. La API de GitHub lo confirma para mi cuenta: el ruleset responde `current_user_can_bypass: pull_requests_only`. Además adopté como regla de trabajo fusionar solo cuando los cinco checks estaban en verde: así fue en los cinco PRs fusionados (#4, #10, #11, #12 y #13; sus checks están en cada PR). En un equipo de dos o más personas, el bypass se quitaría.

## Ejecución en local

Antes de configurar GitHub ejecuté los mismos comandos que corre el pipeline, con JDK 21 y Docker Desktop:

```text
$ mvn -B verify
[INFO] Tests run: 60, Failures: 0, Errors: 0, Skipped: 0
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
[INFO] All coverage checks have been met.
[INFO] BUILD SUCCESS

$ docker compose up -d --build
 Container reservas-postgres-1  Started
 Container reservas-postgres-1  Healthy
 Container reservas-app-1  Started
$ docker inspect -f '{{.State.Health.Status}}' reservas-app-1
healthy
$ docker compose exec app id
uid=10001(reservas) gid=10001(reservas) groups=10001(reservas)

$ scripts/sca.sh
│ pom.xml │ pom  │        0        │
$ scripts/escaneo-imagen.sh reservas:local
│ reservas:local (ubuntu 24.04) │ ubuntu │        0        │
│ app/app.jar                   │  jar   │        0        │
$ scripts/secretos.sh
INF 4 commits scanned.
INF no leaks found
$ scripts/sbom.sh reservas:local
==> SBOM en reportes/sbom-imagen.cdx.json: 223 componentes (85 librerías Java, 136 paquetes del sistema operativo)
```

- Las 60 pruebas son las unitarias (surefire) y las 4 las de integración con Testcontainers (failsafe). Desde que agregué la regla 5 de ArchUnit son 61 unitarias.
- La cobertura de líneas del paquete `dominio` en el reporte de JaCoCo (`target/site/jacoco/jacoco.csv`) es de 71 de 71 líneas (100 %).
- La salida está recortada a las líneas relevantes; los archivos completos quedaron en `reportes/evidencias/` de mi copia local (`reportes/` está en `.gitignore`).

Una nota práctica: la primera ejecución de `escaneo-imagen.sh` falló con `context deadline exceeded`. No era una vulnerabilidad: Trivy estaba descargando por primera vez su base de datos de Java (el contenedor llevaba 1,1 GB descargados según `docker stats`) y agotó su tiempo límite, que por defecto es de 5 minutos. Con la caché `trivy-cache` ya llena, la segunda ejecución terminó sin errores y con 0 vulnerabilidades. Es un buen ejemplo de por qué un job rojo hay que leerlo antes de concluir algo.
