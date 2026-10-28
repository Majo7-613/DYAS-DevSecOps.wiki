# Reversión

La reversión funciona porque las imágenes son inmutables (se despliegan por digest) y los datos viven en un volumen aparte: volver atrás es desplegar la imagen anterior, sin reconstruir nada y sin tocar PostgreSQL.

`scripts/deploy.sh` guarda en `~/.reservas-despliegue/actual` y `~/.reservas-despliegue/anterior` la referencia de lo desplegado. `scripts/rollback.sh` sin argumentos vuelve a `anterior`; con un argumento, a esa imagen. En los dos casos termina con la prueba de humo.

Probé la reversión de tres formas: en local, automática (por el ejercicio 5) y manual desde GitHub.

## 1. En local

```text
$ scripts/deploy.sh reservas:v1 && scripts/smoke-test.sh 1.0.0-v1    -> Prueba de humo superada
$ scripts/deploy.sh reservas:v2 && scripts/smoke-test.sh 1.0.0-v2    -> Prueba de humo superada
$ cat ~/.reservas-despliegue/actual ~/.reservas-despliegue/anterior
reservas:v2
reservas:v1
$ scripts/rollback.sh
==> Reversión a reservas:v1
==> reservas:v1 desplegada y saludable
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
==> Desplegando ghcr.io/majo7-613/dyas-devsecops:sha-8cffa0f@sha256:7ab809ffa6ad...
  ok  versión 1.1.0+sha.8cffa0f
==> Prueba de humo superada                         <- el servicio responde, solo que lento
    ✗ 'p(95)<500' p(95)=619.98ms
level=error msg="thresholds on metrics 'http_req_duration' have been crossed"

# Paso "Reversión automática" (if: failure())
==> Reversión a ghcr.io/majo7-613/dyas-devsecops:sha-b4e3e12@sha256:e2cebc5ca2df...
==> Desplegando ghcr.io/majo7-613/dyas-devsecops:sha-b4e3e12@sha256:e2cebc5ca2df...
==> ghcr.io/majo7-613/dyas-devsecops:sha-b4e3e12@sha256:e2cebc5ca2df... desplegada y saludable
==> Prueba de humo contra http://localhost:8090
  ok  health UP
  ok  versión desplegada: {"app":{"version":"1.1.0+sha.b4e3e12"}}
  ok  sin credenciales responde 401
  ok  reserva creada (aaf75451-b0c2-47d0-a5df-400d0bcf8260)
  ok  reserva consultada
  ok  reserva cancelada
==> Prueba de humo superada
```

4. El job queda **en rojo a propósito**: la versión nueva no pasó la verificación, aunque producción ya volvió a la anterior. Así el equipo se entera, y la ejecución cuenta como fallo en las métricas DORA.
5. El código de `main` todavía tenía la demora, así que lo corregí con `git revert` en el [PR #13](https://github.com/Majo7-613/DYAS-DevSecOps/pull/13). Su [CD](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40604898282) desplegó `1.1.0+sha.af08e97` con p95 = 30 ms.

Tiempo entre el despliegue fallido y la restauración: unos 6 minutos, casi todo el tiempo de la prueba de carga y del arranque del contenedor.

## 3. Reversión manual desde GitHub

*Actions → CD → Run workflow* con el tag de la imagen. El job **Reversión manual** valida el texto del tag (solo `[A-Za-z0-9._-]`, para que no se pueda inyectar un comando), verifica la firma, despliega y ejecuta la prueba de humo.

| Ejecución | Tag pedido | Versión antes | Versión después | Resultado |
|---|---|---|---|---|
| [40606488070](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40606488070/job/122547158237) | `1.1.0` | `1.1.0+sha.af08e97` | `1.1.0+sha.af08e97` | ✅ (ver nota) |
| [40606642456](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40606642456/job/122547675813) | `sha-b4e3e12` | `1.1.0+sha.af08e97` | **`1.1.0+sha.b4e3e12`** | ✅ |

Log de la segunda:

```text
==> Firma válida: ghcr.io/majo7-613/dyas-devsecops@sha256:e2cebc5ca2df...
==> Reversión a ghcr.io/majo7-613/dyas-devsecops:sha-b4e3e12@sha256:e2cebc5ca2df...
  ok  versión desplegada: {"app":{"version":"1.1.0+sha.b4e3e12"}}
==> Prueba de humo superada

$ curl -s http://localhost:8090/actuator/info
{"app":{"version":"1.1.0+sha.b4e3e12"}}
```

**Nota sobre la primera:** la reversión "a `1.1.0`" no cambió nada, porque la etiqueta `1.1.0` ya apuntaba a la imagen de `af08e97`: cada push a `main` con `<version>1.1.0</version>` la vuelve a publicar. La prueba de humo pasó, pero la versión resultante no era la que yo creía pedir. Por eso la rúbrica pide **verificar la versión resultante** y no solo que el servicio responda: con `/actuator/info` se ve exactamente qué commit quedó. La reversión se hace con la etiqueta inmutable `sha-<commit>`. Lo analizo en [Despliegue](Despliegue#hallazgo-las-etiquetas-de-versi%C3%B3n-son-mutables).

## Procedimiento de reversión (runbook)

1. Identificar la versión buena anterior: en el paquete de GHCR o en el historial de *Actions → CD*, la última ejecución verde de **Desplegar y verificar** (su resumen muestra `sha-<commit>`).
2. *Actions → CD → Run workflow* → tag `sha-<commit>` → *Run*.
3. Comprobar que el job **Reversión manual** terminó en verde y que `curl http://<máquina>:8090/actuator/info` responde la versión esperada.
4. Corregir el código en `main` con `git revert` por Pull Request, para que el siguiente despliegue no vuelva a traer el problema.

Si GitHub no estuviera disponible: en la máquina del runner, `scripts/rollback.sh` (vuelve a la anterior) o `scripts/rollback.sh ghcr.io/majo7-613/dyas-devsecops:sha-<commit>` con las variables del `.env`.
