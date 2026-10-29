# Despliegue continuo

Cada cambio que llega a `main`, y cada tag `vX.Y.Z`, se publica como imagen versionada y firmada, y se despliega automáticamente en la máquina del runner, donde se verifica con la prueba de humo y el SLO. No hay pasos manuales entre el merge y producción.

## Vista de despliegue

```text
GitHub (nube)                                         Máquina del equipo (Windows 11 + WSL2 Ubuntu)
┌────────────────────────────────────┐               ┌──────────────────────────────────────────────┐
│ cd.yml                             │               │ Runner "dyas-wsl"  [self-hosted, linux, dyas]│
│  CI ─► Publicar ─► (cola) ─────────┼──── HTTPS ───►│  (conexión saliente: el runner pregunta)     │
│                     │              │   saliente    │       │                                      │
│                     ▼              │               │       ▼  docker compose (Docker Desktop)     │
│  ghcr.io/majo7-613/dyas-devsecops  │◄── pull ──────│  ┌──────────────┐    ┌───────────────────┐   │
│   :1.1.0  :sha-<commit>            │  por digest   │  │ app :8090    │───►│ postgres (volumen │   │
│   + firma cosign + SBOM            │               │  │ uid 10001    │    │ datos-postgres)   │   │
└────────────────────────────────────┘               │  └──────────────┘    └───────────────────┘   │
                                                     │   ~/.reservas-despliegue/{actual,anterior}   │
                                                     └──────────────────────────────────────────────┘
```

## Imagen en GHCR

Paquete público: [`ghcr.io/majo7-613/dyas-devsecops`](https://github.com/users/Majo7-613/packages/container/package/dyas-devsecops)

| Etiquetas | Origen |
|---|---|
| `1.0.0`, `sha-788439c` | Primer push de `main` (versión del taller) |
| `sha-b4e3e12` | Merge de #11 y tag `v1.1.0` |
| `sha-8cffa0f` | Merge de #12 (ejercicio 5, la versión lenta) |
| `sha-af08e97` | Merge de #13 (revert del ejercicio 5) |
| `1.1.0`, `sha-43b8bb9` | Merge de #14 (corrección del `CHANGELOG.md`), la versión que está en producción |

La etiqueta `1.1.0` la vuelve a publicar cada push a `main`, por eso hoy apunta a `sha-43b8bb9` (ver el hallazgo sobre etiquetas mutables, más abajo).

Cada imagen se publica con dos etiquetas, **la versión y el SHA corto del commit**, nunca `latest`. El job **Publicar la imagen en GHCR** la construye, la vuelve a escanear con Trivy (la misma imagen que va a publicar), genera el SBOM, publica, firma el digest con cosign y adjunta el SBOM como atestación. Es el único job con `packages: write` e `id-token: write`.

## Runner autohospedado

| Dato | Valor |
|---|---|
| Nombre | `dyas-wsl` |
| Etiquetas | `self-hosted`, `Linux`, `X64`, `dyas` |
| Estado | Online. Instalado como servicio de systemd con `svc.sh`: sigue corriendo al cerrar la terminal y arranca solo cuando WSL inicia (lo comprobé después de reiniciar el computador: el servicio estaba `active (running)` al abrir WSL). Para que despliegue también tiene que estar abierto Docker Desktop. |
| Máquina | Windows 11 con WSL2 (Ubuntu), Docker Desktop con integración WSL |
| Usuario | `majoa`, mi usuario de WSL (grupos `docker` y `sudo`; ver el riesgo aceptado en la [reflexión](Reflexion-final), pregunta 4) |
| Versión | 2.338.2 |

El runner se conecta a GitHub hacia afuera y pregunta si hay trabajos: no hay que abrir puertos de entrada en la máquina. Los jobs que lo usan (`desplegar` y `revertir`) **solo** se ejecutan en push a `main`, en tags y con *Run workflow*, nunca en un Pull Request, y solo si la variable de repositorio `DESPLIEGUE` vale `activo`.

## Environment `produccion`

*Settings → Environments → produccion*

| Configuración | Valor |
|---|---|
| Deployment branches and tags | Solo `main` y el patrón de tags `v*` |
| **Secrets** | `POSTGRES_PASSWORD`, `GESTOR_CLAVE`, `CONSULTA_CLAVE` (generadas aleatoriamente con 24 bytes de un generador criptográfico; nadie las escribió a mano y no están guardadas en ningún archivo) |
| **Variables** | `POSTGRES_DB=reservas`, `POSTGRES_USER=reservas`, `GESTOR_USUARIO=gestor`, `CONSULTA_USUARIO=consulta`, `APP_URL=http://localhost:8090` |

Variable de repositorio: `DESPLIEGUE=activo`.

En los logs, los secretos aparecen como `***`:

```text
env:
  POSTGRES_DB: reservas
  POSTGRES_USER: reservas
  POSTGRES_PASSWORD: ***
  GESTOR_USUARIO: gestor
  GESTOR_CLAVE: ***
  CONSULTA_USUARIO: consulta
  CONSULTA_CLAVE: ***
  BASE_URL: http://localhost:8090
```

Una precaución que tomé: antes de activar `DESPLIEGUE` apagué el stack local con `docker compose down -v`. El runner usa el mismo Docker Desktop y el mismo proyecto de Compose. Si hubiera quedado el volumen de PostgreSQL creado con la clave del `.env` local, PostgreSQL habría ignorado la clave nueva del secreto (solo la usa al inicializar el volumen) y la aplicación no habría podido conectarse.

## Ejecución de CD en verde

[CD del merge de #11, ejecución 40599218703](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40599218703):

| Job | Resultado |
|---|---|
| [CI / Build, pruebas, cobertura y arquitectura](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40599218703/job/122525238671) | ✅ success |
| [CI / SAST (CodeQL)](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40599218703/job/122525239173) | ✅ success |
| [CI / SCA (dependencias con Trivy)](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40599218703/job/122525292610) | ✅ success |
| [CI / Secretos (Gitleaks)](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40599218703/job/122525236258) | ✅ success |
| [CI / Imagen Docker y escaneo (Trivy)](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40599218703/job/122525239389) | ✅ success |
| [Publicar la imagen en GHCR](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40599218703/job/122525316535) | ✅ success |
| [Desplegar y verificar](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40599218703/job/122526178365) (runner `dyas-wsl`) | ✅ success |

Esta ejecución es el segundo intento: el primero falló en Gitleaks por la rama del ejercicio 2, y lo volví a ejecutar después de borrarla (ver [Controles de seguridad](Controles-de-seguridad#un-efecto-que-no-esperaba-gitleaks-revisa-todas-las-ramas)).

Log del job [Desplegar y verificar](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40599218703/job/122526178365):

```text
==> Descargando ghcr.io/majo7-613/dyas-devsecops:sha-b4e3e12 para obtener su digest
==> Verificando la firma de ghcr.io/majo7-613/dyas-devsecops@sha256:f144871708d6...
==> Firma válida: ghcr.io/majo7-613/dyas-devsecops@sha256:f144871708d6...
==> Desplegando ghcr.io/majo7-613/dyas-devsecops:sha-b4e3e12@sha256:f144871708d6...
==> ghcr.io/majo7-613/dyas-devsecops:sha-b4e3e12@sha256:f144871708d6... desplegada y saludable
==> Prueba de humo contra http://localhost:8090
  ok  health UP
  ok  versión 1.1.0+sha.b4e3e12
  ok  sin credenciales responde 401
  ok  reserva creada (65396255-4df8-44ba-8eb4-4bf630fc8225)
  ok  reserva consultada
  ok  reserva cancelada
==> Prueba de humo superada
...
    ✓ 'rate>0.99' rate=100.00%
...
    ✓ 'p(95)<500' p(95)=25ms
...
    ✓ 'rate<0.01' rate=0.00%
```

Comprobación desde la máquina:

```text
$ curl -s http://localhost:8090/actuator/info
{"app":{"version":"1.1.0+sha.b4e3e12"}}
```

La prueba de humo no solo verifica que el servicio responde: verifica que **la versión desplegada es la esperada**, que sin credenciales responde 401 y que el flujo principal (crear, consultar y cancelar una reserva) funciona contra la base de datos real.

## Estado final de producción

Después de los ejercicios, producción había quedado en `sha-b4e3e12` por la reversión manual de prueba, y la última ejecución de CD era la del ejercicio 6, que falla a propósito. Por eso el badge de CD del README se veía en rojo. Primero volví a desplegar la última versión de `main` con *Run workflow* y el tag `sha-af08e97` ([ejecución 40806029626](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40806029626)).

Después fusioné el [PR #14](https://github.com/Majo7-613/DYAS-DevSecOps/pull/14), que corrige el `CHANGELOG.md`. Su CD ([ejecución 40874376042](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40874376042)) pasó todos los jobs y desplegó la versión final ([job](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40874376042/job/123451519567)):

```text
==> Firma válida: ghcr.io/majo7-613/dyas-devsecops@sha256:60f0cf837a41e47b4cc947b9a0c1877771e15a59f16aa0c40fb7896b4c3d1275
...
  ok  versión 1.1.0+sha.43b8bb9
...
==> Prueba de humo superada
...
    ✓ 'p(95)<500' p(95)=35.51ms
...
    ✓ 'rate<0.01' rate=0.00%

$ curl -s http://localhost:8090/actuator/info
{"app":{"version":"1.1.0+sha.43b8bb9"}}
```

Producción corre la misma versión que `main` (`43b8bb9`) y el badge de CD está en *passing*.

## Versión 1.1.0

1. [PR #11](https://github.com/Majo7-613/DYAS-DevSecOps/pull/11): `<version>1.1.0</version>` en el `pom.xml` y [`CHANGELOG.md`](https://github.com/Majo7-613/DYAS-DevSecOps/blob/main/CHANGELOG.md).
2. Tag anotado `v1.1.0` sobre el merge (`b4e3e12`) y push del tag.
3. [CD del tag, ejecución 40600721038](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40600721038): todos los jobs en verde. [Desplegar y verificar](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40600721038/job/122529913642) con p95 = 26 ms.
4. [Release v1.1.0](https://github.com/Majo7-613/DYAS-DevSecOps/releases/tag/v1.1.0) con la imagen y los cambios.

### Hallazgo: las etiquetas de versión son mutables

Cuando hice la [reversión manual](Reversion) a la etiqueta `1.1.0`, se desplegó `1.1.0+sha.af08e97`, **no** la build del tag `v1.1.0` (`b4e3e12`). La causa es que el `pom.xml` sigue diciendo `1.1.0`, y cada push a `main` (incluidos #12 y #13) vuelve a publicar la etiqueta `1.1.0` apuntando a la imagen nueva. Lo mismo pasó con `sha-b4e3e12`: el CD de `main` y el del tag construyeron el mismo commit dos veces, y la etiqueta quedó apuntando al segundo digest (`e2cebc5…` en lugar de `f144871…`), porque la construcción no es reproducible byte a byte.

Conclusiones:

- La única identidad realmente inmutable es el **digest** (`sha256:…`). Por eso el pipeline despliega `imagen:tag@sha256:…` y no solo la etiqueta.
- Para reversiones se debe usar `sha-<commit>`, y la etiqueta de versión solo debería publicarse desde los tags `vX.Y.Z`. La mejora sería que el CD de `main` publique solo `sha-<commit>` (o una versión `1.1.0-SNAPSHOT+sha…`) y que `1.1.0` la publique únicamente el tag.
