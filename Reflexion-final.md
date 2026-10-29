# Reflexión final

Respondo las seis preguntas con lo que pasó en este taller y con lo que implica para nuestro proyecto del curso, **AsisTec** ([amyjeanine/soporte-tecnico-corte2](https://github.com/amyjeanine/soporte-tecnico-corte2)): el sistema de soporte técnico en aulas donde el docente escanea un QR y la solicitud se asigna al técnico más cercano de su sede. El backend es Node.js con arquitectura hexagonal (Express, Socket.IO, SQLite, JWT) y el cliente es una app Expo. Para no hablar en abstracto, ejecuté sobre una copia local de AsisTec los mismos controles de este taller (Gitleaks y Trivy) y revisé su código con los criterios del pipeline. Los hallazgos están en la sección [AsisTec frente a los controles del taller](#asistec-frente-a-los-controles-del-taller).

## 1. ¿Qué diferencia hay entre un hallazgo de SAST, uno de SCA y uno del escaneo de la imagen?

La diferencia es **de quién es el código** y **en qué capa** está el problema:

| | SAST | SCA | Escaneo de imagen |
|---|---|---|---|
| Analiza | El código que **escribimos** | Las librerías que **declaramos** (y sus transitivas) | Todo lo que **quedó dentro** del artefacto: sistema operativo, runtime y librerías |
| Cómo encuentra | Patrones y flujo de datos en el código fuente, sin ejecutarlo | Compara nombre y versión con bases de CVE publicados | Igual que SCA, pero sobre los paquetes instalados en la imagen |
| Quién lo corrige | Nosotros, cambiando el código | Subiendo la versión de la librería | Cambiando la imagen base o la versión de la librería |
| En este taller | `java/spring-disabled-csrf-protection` en `SeguridadConfig` (H-01) | `commons-text 1.9`, CVE-2022-42889 (ejercicio 1); Tomcat 11.0.24 y Jackson 3.1.5 (H-03, H-04) | Paquetes de Ubuntu de `eclipse-temurin` (H-05), y `commons-text` dentro de `app.jar` |

Un SAST no puede saber que una librería tiene un CVE, porque no analiza el código de terceros, y un SCA no puede saber que mi propio código desactiva CSRF. El ejercicio 1 muestra que SCA y escaneo de imagen se solapan en las librerías Java, pero no son lo mismo: el escaneo de imagen ve lo que **realmente se ejecuta**. Si una librería entrara a la imagen por otro camino (un `COPY` de un `.jar`, un paquete instalado con `apt`), SCA no la vería y la imagen sí.

**En AsisTec** encontré un ejemplo real de cada uno:

- **SAST:** `backend/src/server.js` arranca con `secretoJwt: process.env.JWT_SECRET || 'secreto-de-desarrollo'` (y `config/contenedor.js` tiene el mismo valor por defecto). Si alguien inicia el backend con `npm start` sin definir `JWT_SECRET`, los tokens quedan firmados con un secreto que **cualquiera puede leer en el repositorio**, y entonces cualquiera puede fabricar un token de ADMIN. Es una credencial escrita en el código, el tipo de problema que buscan las reglas de SAST sobre credenciales en el código fuente (CodeQL tiene la consulta `js/hardcoded-credentials`; no lo ejecuté sobre AsisTec, así que no afirmo que la marque). Docker Compose sí lo previene (`JWT_SECRET: ${JWT_SECRET:?...}` detiene el arranque), pero el código debería hacer lo mismo: fallar si falta el secreto, sin valor por defecto, como hace `application.properties` en este taller.
- **SCA:** Trivy sobre `backend/package-lock.json` encontró **`body-parser 1.20.8`, CVE-2026-111181 (HIGH, denegación de servicio), corregido en 1.20.9**. Nadie lo declaró: llega como dependencia transitiva de Express. Con el umbral de este taller (HIGH o CRITICAL con corrección), el job de SCA de AsisTec **fallaría hoy**. Express declara `"body-parser": "~1.20.5"`, así que la versión corregida 1.20.9 cabe en ese rango: basta con actualizar el lockfile (`npm update body-parser`). Con Dependabot activo para npm, sería una de las actualizaciones que propone.
- **Imagen:** el `Dockerfile` usa `node:22.22-bookworm-slim`. Lo que escanearía Trivy ahí no son las librerías npm (eso ya lo cubre SCA) sino los paquetes de Debian *bookworm* **y el propio binario de Node.js**, que viene en la imagen base. Un CVE de Node (por ejemplo en su servidor HTTP) no aparece en `package-lock.json`, pero sí en la imagen. Es el ejemplo más claro de por qué los dos controles no son lo mismo.

## 2. ¿Por qué Gitleaks revisa todo el historial y no solo los archivos actuales?

Porque Git **no olvida**. Un secreto borrado en un commit posterior sigue en el commit anterior, y cualquiera que clone el repositorio lo tiene completo: `git log -p` o `git show <commit>` lo muestran. En un repositorio público, ese "cualquiera" es literalmente cualquier persona con internet.

Lo comprobé en el ejercicio 2: después de borrar la línea, el archivo de la rama era **idéntico** al de `main` y Gitleaks siguió fallando y señalando el commit `d38a3be`. Y comprobé algo más fuerte: mientras la rama existía, **falló también el CD de `main`**, porque el pipeline descarga todas las ramas y Gitleaks revisó también la del ejercicio (el reporte de `main` señaló `d38a3be`). Un secreto en una rama "de prueba" de un repositorio público está tan expuesto como uno en `main`.

La consecuencia práctica: cuando se filtra un secreto, borrar la línea no sirve de nada. Hay que **rotarlo** (invalidarlo en el proveedor y generar uno nuevo), y reescribir el historial solo es un complemento, porque las copias que ya existen no se pueden recuperar.

También aprendí que la detección es heurística: mi primera llave hexadecimal no se detectó porque su entropía quedó por debajo de 3.5. Gitleaks es una red de seguridad, no un permiso para poner secretos en el código.

**En AsisTec** ejecuté Gitleaks sobre el historial completo (4 commits) y encontró **44 hallazgos `jwt`**, todos en el commit inicial `e48bf46`:

| Archivo | Hallazgos |
|---|---|
| `perf/resultados/*-resumen.json` (6 archivos de k6) | 42 |
| `docs/evidencias/reporte-pruebas.html` | 2 |

Los 42 de k6 son **tokens de sesión reales**: 7 por archivo, que son exactamente los 7 inicios de sesión de `prepararDatos()` en `perf/scripts/comun.js` (docente, docente.norte, admin y cuatro técnicos), **incluido el rol ADMIN**. Quedaron guardados porque las pruebas usan esa función como `setup()` y `perf/correr.sh` exporta el resumen con `--summary-export`, que incluye `setup_data` con los tokens. Decodifiqué su campo `exp` (sin usarlos): vencieron entre el 23 y el 27 de septiembre de 2026 (duran 8 horas, según `CredencialesJWT`), así que hoy no sirven para entrar. Los 2 del reporte HTML están dentro del JavaScript minificado del generador del reporte y no se decodifican como un token: probablemente son **falsos positivos**, que también habría que registrar como tales.

Aun así, el pipeline de AsisTec **fallaría en el job de secretos**, y hay dos decisiones que tomar y registrar:

1. **Si el backend de las pruebas de carga corría con el secreto por defecto** (`'secreto-de-desarrollo'`, ver la pregunta 1), el problema no son esos tokens vencidos, sino que el secreto con el que se firmaron es público. Cualquiera podría fabricar tokens nuevos sin vencer. La corrección es quitar el valor por defecto y usar un secreto aleatorio por entorno.
2. **Los tokens vencidos** se pueden registrar como riesgo aceptado (con la fecha de expiración como justificación) en un `docs/seguridad.md` de AsisTec, o limpiar los reportes antes de guardarlos (que `perf/correr.sh` quite los tokens del resumen de k6).

Y hay un caso que Gitleaks **no** detectó, igual que mi primera llave del ejercicio 2: `backend/src/config/datosIniciales.js` crea los usuarios de prueba con claves como `admin123` y `docente123`. Tienen tan poca entropía que la regla genérica no las marca (están también en `perf/scripts/comun.js`). Y no es un riesgo teórico: `server.js` llama a `sembrar(contenedor)` en cada arranque, y `sembrar` crea esos usuarios siempre que la base no tenga técnicos. Es decir, **cualquier despliegue nuevo, con el volumen vacío, queda con `admin`/`admin123`**, y cualquiera que lea el repositorio entraría como coordinador. Los datos de demostración no deberían cargarse fuera del entorno local, o sus claves deberían llegar por variables de entorno.

## 3. ¿Por qué el umbral de la imagen es menos estricto que el de las dependencias? ¿Lo endurecerían?

| Control | Umbral |
|---|---|
| SCA (dependencias) | HIGH o CRITICAL **con corrección** |
| Imagen | Solo CRITICAL **con corrección** |

La razón es el **control que tenemos sobre cada cosa**. Las dependencias las elegimos nosotros en el `pom.xml`: si una tiene un HIGH corregido, subir la versión está en nuestras manos y suele ser inmediato (H-03 y H-04 se corrigieron fijando `tomcat.version` y `jackson-bom.version`). Los paquetes del sistema operativo, en cambio, vienen en la imagen base (`eclipse-temurin` sobre Ubuntu 24.04), y cuándo se publica una versión de esa imagen con la corrección no depende de nosotros. Un umbral más estricto en la imagen podría bloquear despliegues por algo que no podemos arreglar ese día.

El reporte completo de la imagen de este taller (`reportes/trivy-imagen.json`, todas las severidades) lo muestra: **0 CRITICAL, 0 HIGH, 27 MEDIUM y 4 LOW**, y las 31 sin corrección publicada (estado `affected`), todas en paquetes de Ubuntu. Es el hallazgo H-05 de `docs/seguridad.md`. Con el umbral actual no bloquean, y con cualquier umbral "con corrección" tampoco, porque no hay versión que las corrija.

Las dos tienen **"con corrección"** por la misma lógica: un gate que falla por algo sin solución disponible solo enseña al equipo a ignorarlo.

**¿Lo endurecería?** Sí, en dos pasos:

1. **Reducir la superficie antes de endurecer el umbral.** Con una imagen *distroless* o Alpine quedan muchos menos paquetes del sistema, y por lo tanto menos vulnerabilidades posibles. Según ese reporte, la imagen de este taller no tiene HIGH, así que **subir el umbral de la imagen a HIGH con corrección no bloquearía nada ahora** y sí protegería en el futuro: lo endurecería.
2. **Que el escaneo no dependa del momento de construir.** Con el SBOM de cada imagen y `trivy sbom` en un workflow programado se detectan CVE publicados **después** de desplegar, sin reconstruir. Eso aporta más que un umbral más estricto en el momento del build.

En AsisTec lo endurecería más que aquí, porque guarda datos personales (la tabla de usuarios guarda nombre y correo institucional, y cada solicitud guarda la ubicación completa: sede, edificio, salón y equipo). Además, a diferencia de este servicio de reservas, en un uso real el docente escanea el QR desde su celular o su navegador, así que el backend tendría que quedar accesible desde la red de la universidad. Su punto de partida es bueno: el `Dockerfile` ya usa una imagen *slim* con versión fija (`node:22.22-bookworm-slim`), multi-etapa, sin dependencias de desarrollo, con el usuario `node` sin privilegios y con `HEALTHCHECK`. El siguiente paso sería una imagen *distroless* de Node, que no trae shell ni gestor de paquetes, y un umbral HIGH para la imagen.

## 4. ¿Qué riesgo introduce el runner autohospedado y cómo lo mitigaron?

El runner **ejecuta en mi máquina lo que diga el workflow**. Si alguien pudiera hacer que un workflow con `runs-on: self-hosted` corriera código suyo (un Pull Request desde un fork de este repositorio público), tendría una terminal en mi computador con acceso a Docker. Y acceso a Docker es casi acceso de administrador: puede montar el disco del host en un contenedor. También podría robar los secretos del environment, envenenar la caché o dejar un proceso persistente para el siguiente job.

Mitigaciones que quedaron aplicadas:

| Mitigación | Cómo |
|---|---|
| El runner nunca corre código de un Pull Request | Los jobs `desplegar` y `revertir` solo se ejecutan con `push` a `main`, tags `v*` y `workflow_dispatch`; `ci.yml` (lo que corre en PRs) usa solo `ubuntu-latest`. Además, `AGENTS.md` prohíbe `self-hosted` en jobs de PR. |
| Nadie cambia los workflows sin revisión | El ruleset exige Pull Request para llegar a `main`; un cambio a `runs-on` aparece en el diff. |
| Los secretos solo llegan a ramas confiables | El environment `produccion` solo acepta `main` y tags `v*`. |
| Mínimo privilegio en el token | `desplegar` tiene `contents: read` y `packages: read`; no puede publicar imágenes ni escribir en el repositorio. |
| El runner no necesita puertos de entrada | El runner se conecta hacia afuera y pregunta por trabajos; no hay que abrir ningún puerto para que GitHub llegue a la máquina. PostgreSQL solo escucha en `127.0.0.1`. |
| El runner no despliega cualquier cosa | Verifica la firma: solo imágenes construidas por `cd.yml` de este repositorio (comprobado en el ejercicio 6). |
| Contribuidores externos | *Settings → Actions → General*: **Require approval for all external contributors** (`approval_policy: all_external_contributors`). |

Riesgos que **acepto** y anoto:

- El runner corre con mi usuario de WSL, que pertenece a los grupos `docker` y `sudo`. `sudo` pide contraseña (lo comprobé: `sudo: a password is required`), pero pertenecer a `docker` ya equivale a ser root dentro de WSL.
- WSL2 **no aísla** el runner de Windows: desde WSL se puede leer el disco de Windows en `/mnt/c`. Se nota incluso en los logs del runner, que al buscar `git` intenta revisar rutas como `/mnt/c/Windows/system32/...`. Un job malicioso tendría acceso a mis archivos de Windows.

El usuario del runner no es un usuario dedicado sin privilegios, como recomienda el paso 9 del taller. Para un taller en mi computador lo acepto; en un servidor real crearía un usuario solo para el runner, usaría Docker *rootless*, un runner efímero (`--ephemeral`, uno nuevo por job) y una máquina dedicada solo a desplegar, sin archivos personales.

**En AsisTec** el riesgo es mayor que aquí, porque el repositorio es público y el equipo tiene cuatro integrantes: cada cuenta con permiso de escritura es una cuenta más que, si se compromete, puede cambiar un workflow. Si desplegamos en la máquina de un integrante, aplicaría las mismas mitigaciones y además: el ruleset de `main` con aprobación de **otra persona** (algo que yo no pude aprovechar por ser la única integrante de este taller), los jobs del runner solo en `main` y en tags, y el environment con *Required reviewers*. Otra opción es desplegar en la nube desde un job en `ubuntu-latest`, sin runner propio, y documentarlo en un ADR (ya tenemos ADR-001 a ADR-007; sería el ADR-008).

## 5. ¿Qué tendrían que cambiar para pasar de despliegue continuo a entrega continua?

Casi nada del código; es una **decisión de proceso** que GitHub ya soporta:

1. En *Settings → Environments → produccion* activar **Required reviewers** y agregar a la persona responsable (y, opcionalmente, un *wait timer*). Desde ese momento, el job **Desplegar y verificar** se detiene en *Waiting for review* después de publicar la imagen, y solo continúa cuando alguien lo aprueba.
2. Opcionalmente, crear un environment **`pruebas`** sin aprobación, donde se despliegue y se ejecute la prueba de carga automáticamente, y dejar `produccion` con aprobación. Así cada cambio queda **listo y verificado** para producción, y una persona decide **cuándo** desplegarlo.
3. Ajustar la regla de qué se promueve a producción: solo los tags `vX.Y.Z`, y que `main` vaya solo a `pruebas`.

Lo importante es que **no se elimina ninguna verificación**: la imagen sigue construida, escaneada, firmada y probada. Lo único que cambia es quién aprieta el botón final. En AsisTec la entrega continua tiene una razón de negocio concreta: el sistema se usa **durante las clases**, y un despliegue reinicia el contenedor del backend, lo que corta las conexiones de Socket.IO mientras arranca la versión nueva. En esos segundos el técnico no recibe solicitudes nuevas en tiempo real y el docente no ve los cambios de estado hasta que la app se vuelve a conectar. Desplegar con aprobación permite elegir el momento: entre franjas de clase o en la noche, nunca durante el pico de inicio de clases que medimos con k6 (escenario `pico`).

Las métricas DORA lo reflejarían: aumentaría el **tiempo de espera de los cambios**, porque incluye el tiempo que el despliegue espera la aprobación.

## 6. ¿Qué ataque evita la verificación de la firma que no evita el escaneo de la imagen?

La **sustitución o suplantación de la imagen en el registro**: alguien con una credencial filtrada de GHCR (un token personal con `write:packages`) sube una imagen **construida por él** con una etiqueta que parece legítima (`sha-manual`, o incluso sobrescribiendo `1.1.0`). Esa imagen puede tener exactamente la misma base y las mismas librerías que una buena, más una puerta trasera en el código, por ejemplo un usuario administrador fijo o el envío de las credenciales a un servidor externo.

- El **escaneo de imagen** la aprobaría: busca CVE **conocidos** en paquetes conocidos. Una puerta trasera nueva en código propio no es un CVE, y la imagen no tiene ninguna vulnerabilidad publicada.
- La **verificación de la firma** la rechaza: no le importa *qué* tiene la imagen, sino **quién la construyó**. Solo pasa una imagen cuyo digest firmó `cd.yml` de este repositorio desde `main` o un tag, después de pasar todos los controles. Una imagen subida a mano no tiene esa firma, y no se puede falsificar sin el token OIDC de un job de este workflow.

Lo comprobé de dos formas. En el ejercicio 6 subí a GHCR una imagen `sha-manual` construida en mi máquina con el mismo código: la reversión manual a esa etiqueta falló con `Error: no signatures found` → `FIRMA NO VÁLIDA … No se despliega`, y producción no cambió ([ejecución 40777498411](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40777498411/job/123130475534)). Y con la verificación local, la misma imagen buena da `Firma válida` para `Majo7-613/DYAS-DevSecOps` y `FIRMA NO VÁLIDA` si se exige que venga del repositorio del profesor. Y como el despliegue usa el **digest** verificado (`imagen:tag@sha256:...`), cerrar esta puerta también resuelve un problema que vi en este taller: las etiquetas se pueden sobrescribir (le pasó a `1.1.0` y a `sha-b4e3e12`), pero el digest no.

El escaneo responde "¿esta imagen tiene vulnerabilidades conocidas?" y la firma responde "¿esta imagen es la que construyó mi pipeline?". Son preguntas distintas y hacen falta las dos.

## AsisTec frente a los controles del taller

Resumen de lo que pasaría si a AsisTec le pusiéramos hoy el pipeline de este taller. Los resultados de Gitleaks y Trivy son de ejecuciones mías sobre una copia local del repositorio (commit `9f8d821`). Las cifras de pruebas, escaneo y carga son las que reporta el README de AsisTec (no volví a ejecutar sus pruebas). Lo demás sale de leer el código.

| Etapa del pipeline | AsisTec hoy | ¿Pasaría? | Qué haría falta |
|---|---|---|---|
| Construcción y pruebas | Según su README: 208 unitarias, 69 de integración y 7 de punta a punta, todas en verde. El umbral de cobertura está en `package.json` (85 % líneas, 75 % ramas) | ✅ según su README | Correrlas en GitHub Actions: hoy el repositorio **no tiene `.github/workflows/`**, todo se ejecuta a mano |
| Regla de arquitectura | `tests/unit/arquitectura.test.js` prohíbe a `domain` y `application` importar `express`, `socket.io`, `node:sqlite`, `jsonwebtoken`, `cors`, `qrcode`, `/adapters/` y `/config/` | ✅ según su README | Ver el hueco de abajo |
| SAST | ESLint con `eslint-plugin-security`: 0 hallazgos según su README | ⚠️ | Agregar CodeQL; el secreto por defecto de `server.js` es el tipo de problema que buscan sus reglas de credenciales |
| SCA | `npm audit` se corre a mano en `npm run escaneo` | ❌ | `body-parser 1.20.8` (HIGH con corrección) haría fallar el gate |
| Secretos | Sin control | ❌ | 44 hallazgos: 42 tokens JWT reales (vencidos) y 2 probables falsos positivos; quitar el secreto por defecto y las claves de demostración |
| Imagen | `Dockerfile` multi-etapa, versión fija, usuario sin privilegios, `HEALTHCHECK` | Sin verificar | Escanearla con Trivy en el pipeline (no construí ni escaneé su imagen) |
| SLO | Definido antes de medir: p95 crear ≤ 500 ms y p95 cola ≤ 300 ms, en `docs/pruebas.md`; según su README, baseline y pico lo cumplen | ✅ según su README | Pasarlo a `thresholds` de k6 para que **detenga** el pipeline, y ejecutarlo contra el entorno desplegado |
| Despliegue y reversión | `docker compose up` local | — | Imagen versionada en GHCR, despliegue automático, prueba de humo y reversión |

### El mismo hueco que el ejercicio 7

La prueba de arquitectura de AsisTec busca `require('...')` con una expresión regular y lo compara con una lista de módulos prohibidos. Le pasa exactamente lo que al `ArquitecturaTest` de este taller antes de la regla 5:

- **Node 22 trae `fetch` global.** Un caso de uso podría llamar a un servicio externo con `fetch(...)` sin escribir ningún `require`, y la prueba seguiría en verde.
- **La lista no incluye `node:http`, `node:https`, `node:net` ni `node:fs`.** El dominio podría abrir conexiones o leer archivos sin romper ninguna regla.
- **Solo reconoce `require`.** Un `import()` dinámico no lo detectaría.

La regla que agregaría es la misma idea de `dominioNoAccedeARedNiBaseDeDatos`: prohibir en `domain` y `application` los módulos `node:` de red, archivos y base de datos, y cualquier uso del identificador `fetch`. Mejor aún si se hace con `dependency-cruiser`, que analiza el grafo de dependencias real en lugar de buscar texto.

### Reversión con SQLite

En este taller la reversión funciona porque la imagen cambia y los datos quedan en el volumen de PostgreSQL. AsisTec también guarda los datos en un volumen (`datos-soporte`, con SQLite), así que el mismo mecanismo aplica. Pero hay que tener una precaución: si una versión nueva **cambia el esquema** de la base de datos y después se revierte, la versión anterior se encuentra con un esquema que no conoce. Para que la reversión sea segura, los cambios de esquema tienen que ser compatibles hacia atrás (agregar columnas, no renombrarlas ni borrarlas), o la reversión debe incluir restaurar una copia de la base.

## Lo que me llevo

- **Un control que no se probó en rojo no está demostrado.** Los cuatro PRs bloqueados mostraron que los controles detienen el pipeline. Y el primer intento del ejercicio 2, que **no** se bloqueó, me enseñó más sobre Gitleaks que todos los que sí fallaron.
- **Cada control ve una sola cosa.** El ejercicio 5 pasó las pruebas, la arquitectura y los cuatro controles de seguridad, y solo lo detuvo la prueba de carga contra el entorno real. El ejercicio 7 pasó todo hasta que escribí la regla que faltaba. El pipeline solo protege lo que alguien convirtió en prueba.
- **Verificar la versión, no solo el estado.** La reversión "a `1.1.0`" terminó en verde y no volvió a la versión que yo creía. Sin `/actuator/info` y sin leer el log, la habría dado por buena.
- **Los umbrales viven en el repositorio.** Nunca tuve que relajar uno para avanzar. Cuando algo falló, la respuesta fue entender y corregir la causa (borrar la rama con el secreto, esperar la caché de Trivy), no bajar el umbral.
- **Para AsisTec**, en orden:
  1. Crear el pipeline en GitHub Actions con los jobs que ya existen a mano (pruebas, cobertura, `arquitectura.test.js`, escaneo) y protegerlo con un ruleset que exija la aprobación de otro integrante.
  2. Quitar el secreto JWT por defecto, actualizar `body-parser` y agregar Gitleaks, Trivy y Dependabot para npm.
  3. Cerrar el hueco de la prueba de arquitectura (`fetch` y módulos `node:` de red).
  4. Convertir el SLO que ya definimos en `thresholds` de k6 que detengan el despliegue.

  Mucho de lo que pide el Proyecto 3 ya lo hicimos en el Corte 2; lo que falta es que esas verificaciones **corran solas y detengan el pipeline**, en lugar de depender de que alguien se acuerde de ejecutarlas.
