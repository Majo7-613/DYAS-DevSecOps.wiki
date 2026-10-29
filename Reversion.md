# Reversión

La reversión funciona porque cada imagen publicada se conserva en GHCR y se despliega por su digest (`sha256:…`, que identifica su contenido y no cambia), y porque los datos viven en un volumen aparte: volver atrás es desplegar la imagen anterior, sin reconstruir nada y sin tocar PostgreSQL.

`scripts/deploy.sh` guarda en `~/.reservas-despliegue/actual` y `~/.reservas-despliegue/anterior` la referencia de lo desplegado. `scripts/rollback.sh` sin argumentos vuelve a `anterior`; con un argumento, a esa imagen. En los dos casos termina con la prueba de humo.

Probé la reversión de tres formas: en local, automática (por el ejercicio 5) y manual desde GitHub.

## 1. En local

```text
$ scripts/deploy.sh reservas:v1 && scripts/smoke-test.sh 1.0.0-v1
...
==> Prueba de humo superada
$ scripts/deploy.sh reservas:v2 && scripts/smoke-test.sh 1.0.0-v2
...
==> Prueba de humo superada
$ cat ~/.reservas-despliegue/actual ~/.reservas-despliegue/anterior
reservas:v2
reservas:v1
$ scripts/rollback.sh
==> Reversión a reservas:v1
==> Desplegando reservas:v1
...
==> reservas:v1 desplegada y saludable
...
==> Prueba de humo contra http://localhost:8090
  ok  health UP
  ok  versión desplegada: {"app":{"version":"1.0.0-v1"}}
  ...
==> Prueba de humo superada

$ scripts/smoke-test.sh 9.9.9; echo "código de salida: $?"
PRUEBA DE HUMO FALLIDA: se esperaba la versión 9.9.9 y responde {"app":{"version":"1.0.0-v1"}}
código de salida: 1
```

La última prueba confirma que la prueba de humo detecta una versión equivocada: si un despliegue dejara corriendo otra imagen, el pipeline fallaría.

## 2. Reversión automática: ejercicio 5

1. [PR #12](https://github.com/Majo7-613/DYAS-DevSecOps/pull/12) agrega `Thread.sleep(600)` en `ReservaController.listar`. Los cinco checks pasan: es un problema de rendimiento, no de lógica ni de seguridad.
2. Al fusionarlo, [CD (ejecución 40604889597)](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40604889597) publica `sha-8cffa0f` y la despliega.
3. En [Desplegar y verificar](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40604889597/job/122543631054):

```text
==> Desplegando ghcr.io/majo7-613/dyas-devsecops:sha-8cffa0f@sha256:7ab809ffa6ad85f9298b8ee9eee4e09d6ab29833fc17f05bb4973b2867a6f685
...
==> Prueba de humo contra http://localhost:8090
  ok  health UP
  ok  versión 1.1.0+sha.8cffa0f
...
==> Prueba de humo superada
...
    ✗ 'p(95)<500' p(95)=619.98ms
...
time="2026-10-27T23:57:40Z" level=error msg="thresholds on metrics 'http_req_duration' have been crossed"
...
==> Reversión a ghcr.io/majo7-613/dyas-devsecops:sha-b4e3e12@sha256:e2cebc5ca2df7438a2c92d01953367ca06d57020d308c8bd2c49dd496203b0b5
==> Desplegando ghcr.io/majo7-613/dyas-devsecops:sha-b4e3e12@sha256:e2cebc5ca2df7438a2c92d01953367ca06d57020d308c8bd2c49dd496203b0b5
...
==> ghcr.io/majo7-613/dyas-devsecops:sha-b4e3e12@sha256:e2cebc5ca2df7438a2c92d01953367ca06d57020d308c8bd2c49dd496203b0b5 desplegada y saludable
...
reservas-postgres-1   postgres:18.6-alpine   "docker-entrypoint.s…"   postgres   45 minutes ago   Up 45 minutes (healthy)   127.0.0.1:5433->5432/tcp
==> Prueba de humo contra http://localhost:8090
  ok  health UP
  ok  versión desplegada: {"app":{"version":"1.1.0+sha.b4e3e12"}}
  ok  sin credenciales responde 401
  ok  reserva creada (aaf75451-b0c2-47d0-a5df-400d0bcf8260)
  ok  reserva consultada
  ok  reserva cancelada
==> Prueba de humo superada
```

La prueba de humo pasó porque el servicio respondía bien, solo que lento; lo detuvo la prueba de carga. Las líneas desde `==> Reversión a` son del paso *Reversión automática* (`if: failure()`). La línea de `reservas-postgres-1` (`Up 45 minutes`) muestra que la reversión solo cambió el contenedor de la aplicación: PostgreSQL y sus datos no se tocaron. En la línea de PostgreSQL se acortaron los espacios de la tabla de `docker compose ps`.

4. El job queda **en rojo a propósito**: la versión nueva no pasó la verificación, aunque producción ya volvió a la anterior. Así el equipo se entera, y la ejecución cuenta como fallo en las métricas DORA.
5. El código de `main` todavía tenía la demora, así que lo corregí con `git revert` en el [PR #13](https://github.com/Majo7-613/DYAS-DevSecOps/pull/13). Su [CD](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40604898282) desplegó `1.1.0+sha.af08e97` con p95 = 30 ms.

Tiempo de restauración medido por `dora.yml` (del despliegue fallido al siguiente despliegue exitoso): **6 minutos**.

## 3. Reversión manual desde GitHub

*Actions → CD → Run workflow* con el tag de la imagen. El job **Reversión manual** valida el texto del tag (solo `[A-Za-z0-9._-]`, para que no se pueda inyectar un comando), verifica la firma, despliega y ejecuta la prueba de humo.

| Ejecución | Tag pedido | Versión antes | Versión después | Resultado |
|---|---|---|---|---|
| [40606488070](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40606488070/job/122547158237) | `1.1.0` | `1.1.0+sha.af08e97` | `1.1.0+sha.af08e97` | ✅ (ver nota) |
| [40606642456](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40606642456/job/122547675813) | `sha-b4e3e12` | `1.1.0+sha.af08e97` | **`1.1.0+sha.b4e3e12`** | ✅ |
| [40777498411](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40777498411/job/123130475534) | `sha-manual` (ejercicio 6, imagen sin firma) | `1.1.0+sha.b4e3e12` | `1.1.0+sha.b4e3e12` (no se desplegó) | ❌ a propósito: firma no válida |
| [40806029626](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40806029626) | `sha-af08e97` (volver a la que era la última versión de `main` en ese momento; después llegó #14) | `1.1.0+sha.b4e3e12` | **`1.1.0+sha.af08e97`** | ✅ |

Log de la segunda:

```text
==> Firma válida: ghcr.io/majo7-613/dyas-devsecops@sha256:e2cebc5ca2df...
...
==> Reversión a ghcr.io/majo7-613/dyas-devsecops:sha-b4e3e12@sha256:e2cebc5ca2df...
...
  ok  versión desplegada: {"app":{"version":"1.1.0+sha.b4e3e12"}}
...
==> Prueba de humo superada

$ curl -s http://localhost:8090/actuator/info
{"app":{"version":"1.1.0+sha.b4e3e12"}}
```

**Nota sobre la primera:** la reversión "a `1.1.0`" no cambió nada, porque la etiqueta `1.1.0` ya apuntaba a la imagen de `af08e97`: cada push a `main` con `<version>1.1.0</version>` la vuelve a publicar. La prueba de humo pasó, pero la versión resultante no era la que yo creía pedir. Por eso la rúbrica pide **verificar la versión resultante** y no solo que el servicio responda: con `/actuator/info` se ve exactamente qué commit quedó. Así que la reversión se pide con la etiqueta `sha-<commit>`, que siempre corresponde al mismo commit. Ojo: tampoco es inmutable del todo, porque si el mismo commit se construye dos veces (en `main` y en el tag) la etiqueta queda en la segunda build, como le pasó a `sha-b4e3e12`. Lo que no cambia nunca es el digest, y el pipeline despliega por digest después de verificar la firma. Lo analizo en [Despliegue](Despliegue#hallazgo-las-etiquetas-de-versi%C3%B3n-son-mutables).

## Procedimiento de reversión (runbook)

1. Identificar la versión buena anterior: en el paquete de GHCR o en el historial de *Actions → CD*, la última ejecución verde de **Desplegar y verificar** (su resumen muestra `sha-<commit>`).
2. *Actions → CD → Run workflow* → tag `sha-<commit>` → *Run*.
3. Comprobar que el job **Reversión manual** terminó en verde y que `curl http://<máquina>:8090/actuator/info` responde la versión esperada.
4. Corregir el código en `main` con `git revert` por Pull Request, para que el siguiente despliegue no vuelva a traer el problema.

Si GitHub no estuviera disponible: en la máquina del runner, `scripts/rollback.sh` (vuelve a la anterior) o `scripts/rollback.sh ghcr.io/majo7-613/dyas-devsecops:sha-<commit>`, exportando antes las variables que pide `docker-compose.yml` (las mismas del environment `produccion`).
