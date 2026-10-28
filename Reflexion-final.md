# Reflexión final

Respondo las seis preguntas con lo que pasó en este taller y con lo que implica para el **Proyecto 3 del curso**, que exige este mismo pipeline (contenerización, integración continua, arquitectura verificada, DevSecOps y despliegue continuo) sobre el sistema de cada equipo.

## 1. ¿Qué diferencia hay entre un hallazgo de SAST, uno de SCA y uno del escaneo de la imagen?

La diferencia es **de quién es el código** y **en qué capa** está el problema:

| | SAST | SCA | Escaneo de imagen |
|---|---|---|---|
| Analiza | El código que **escribimos** | Las librerías que **declaramos** (y sus transitivas) | Todo lo que **quedó dentro** del artefacto: sistema operativo, runtime y librerías |
| Cómo encuentra | Patrones y flujo de datos en el código fuente, sin ejecutarlo | Compara nombre y versión con bases de CVE publicados | Igual que SCA, pero sobre los paquetes instalados en la imagen |
| Quién lo corrige | Nosotros, cambiando el código | Subiendo la versión de la librería | Cambiando la imagen base o la versión de la librería |
| En este taller | `java/spring-disabled-csrf-protection` en `SeguridadConfig` (H-01) | `commons-text 1.9`, CVE-2022-42889 (ejercicio 1); Tomcat 11.0.24 y Jackson 3.1.5 (H-03, H-04) | Paquetes de Ubuntu de `eclipse-temurin` (H-05), y `commons-text` dentro de `app.jar` |

Un SAST no puede saber que una librería tiene un CVE, porque no analiza el código de terceros, y un SCA no puede saber que mi propio código desactiva CSRF. El ejercicio 1 muestra que SCA y escaneo de imagen se solapan en las librerías Java, pero no son lo mismo: el escaneo de imagen ve lo que **realmente se ejecuta**. Si una librería entrara a la imagen por otro camino (un `COPY` de un `.jar`, un paquete instalado con `apt`), SCA no la vería y la imagen sí.

**En el proyecto del curso** cada tipo de hallazgo aparece en un lugar distinto:

- **SAST:** una consulta armada concatenando texto que llega del usuario (inyección SQL o NoSQL), la protección CSRF desactivada en una aplicación que sí usa cookies de sesión, o un secreto con valor por defecto escrito en el código. Lo corrige el equipo cambiando su propio código.
- **SCA:** una dependencia declarada sin versión fija (un rango abierto en `package.json` o una versión que nadie actualiza en el `pom.xml`). Cada instalación puede traer una versión distinta, con CVE nuevos o, en el peor caso, una versión comprometida. Se corrige fijando versiones, con un archivo de bloqueo y con Dependabot.
- **Imagen:** una imagen base grande o sin versión fija (`FROM node`, `FROM openjdk`), o de un runtime que ya no tiene soporte. Trae cientos de paquetes del sistema que la aplicación no usa, y sus CVE ya no se corrigen. Se corrige con una base con versión fija y mínima (Alpine o *distroless*), como hace el `Dockerfile` de este taller.

## 2. ¿Por qué Gitleaks revisa todo el historial y no solo los archivos actuales?

Porque Git **no olvida**. Un secreto borrado en un commit posterior sigue en el commit anterior, y cualquiera que clone el repositorio lo tiene completo: `git log -p` o `git show <commit>` lo muestran. En un repositorio público, además, los commits quedan indexados y hay bots que escanean GitHub buscando llaves pocos minutos después de un push.

Lo comprobé en el ejercicio 2: después de borrar la línea, el archivo de la rama era **idéntico** al de `main` y Gitleaks siguió fallando y señalando el commit `d38a3be`. Y comprobé algo más fuerte: mientras la rama existía, **falló también el CD de `main`**, porque Gitleaks revisa todas las ramas (`git log --all`). Un secreto en una rama "de prueba" de un repositorio público está tan expuesto como uno en `main`.

La consecuencia práctica: cuando se filtra un secreto, borrar la línea no sirve de nada. Hay que **rotarlo** (invalidarlo en el proveedor y generar uno nuevo), y reescribir el historial solo es un complemento, porque las copias que ya existen no se pueden recuperar.

También aprendí que la detección es heurística: mi primera llave hexadecimal no se detectó porque su entropía quedó por debajo de 3.5. Gitleaks es una red de seguridad, no un permiso para poner secretos en el código.

**En el proyecto del curso** los secretos típicos son la clave de la base de datos, las claves de los usuarios o el secreto con el que se firman los tokens de sesión, y las llaves de servicios externos. El más delicado es el secreto de firma de tokens: si se filtra, cualquiera puede **fabricar tokens válidos de cualquier usuario**, es decir, suplantación total. Por eso el pipeline del proyecto debe correr Gitleaks sobre todo el historial desde el primer commit, y conviene revisar una vez si algún `.env` o archivo de log se subió por error en el pasado.

## 3. ¿Por qué el umbral de la imagen es menos estricto que el de las dependencias? ¿Lo endurecerían?

| Control | Umbral |
|---|---|
| SCA (dependencias) | HIGH o CRITICAL **con corrección** |
| Imagen | Solo CRITICAL **con corrección** |

La razón es el **control que tenemos sobre cada cosa**. Las dependencias las elegimos nosotros en el `pom.xml`: si una tiene un HIGH corregido, subir la versión está en nuestras manos y suele ser inmediato (H-03 y H-04 se corrigieron fijando `tomcat.version` y `jackson-bom.version`). Los paquetes del sistema operativo los decide el mantenedor de la imagen base (`eclipse-temurin` sobre Ubuntu): aunque exista la corrección en Ubuntu, la imagen base tarda días en publicarse con ella. Un umbral HIGH en la imagen podría bloquear todos los despliegues por algo que no podemos arreglar ese día. Además, muchos HIGH del sistema operativo están en paquetes que la aplicación nunca usa (utilidades, librerías de terminal), así que el riesgo real es menor.

Las dos tienen **"con corrección"** por la misma lógica: un gate que falla por algo sin solución disponible solo enseña al equipo a ignorarlo.

**¿Lo endurecería?** Sí, en dos pasos:

1. **Reducir la superficie antes de endurecer el umbral.** Con una imagen *distroless* o Alpine quedan pocos paquetes del sistema y desaparece la mayoría de los HIGH. Ahí ya se puede subir el umbral de la imagen a HIGH sin bloquear despliegues por paquetes ajenos.
2. **Que el escaneo no dependa del momento de construir.** Con el SBOM de cada imagen y `trivy sbom` en un workflow programado se detectan CVE publicados **después** de desplegar, sin reconstruir. Eso aporta más que un umbral más estricto en el momento del build.

En el proyecto del curso lo endurecería más que aquí si el sistema guarda datos personales o queda expuesto a Internet. Este servicio de reservas, en cambio, solo corre en la red del equipo.

## 4. ¿Qué riesgo introduce el runner autohospedado y cómo lo mitigaron?

El runner **ejecuta en mi máquina lo que diga el workflow**. Si alguien pudiera hacer que un workflow con `runs-on: self-hosted` corriera código suyo (un Pull Request desde un fork de este repositorio público), tendría una terminal en mi computador con acceso a Docker. Y acceso a Docker es casi acceso de administrador: puede montar el disco del host en un contenedor. También podría robar los secretos del environment, envenenar la caché o dejar un proceso persistente para el siguiente job.

Mitigaciones que quedaron aplicadas:

| Mitigación | Cómo |
|---|---|
| El runner nunca corre código de un Pull Request | Los jobs `desplegar` y `revertir` solo se ejecutan con `push` a `main`, tags `v*` y `workflow_dispatch`; `ci.yml` (lo que corre en PRs) usa solo `ubuntu-latest`. Además, `AGENTS.md` prohíbe `self-hosted` en jobs de PR. |
| Nadie cambia los workflows sin revisión | El ruleset exige Pull Request para llegar a `main`; un cambio a `runs-on` aparece en el diff. |
| Los secretos solo llegan a ramas confiables | El environment `produccion` solo acepta `main` y tags `v*`. |
| Mínimo privilegio en el token | `desplegar` tiene `contents: read` y `packages: read`; no puede publicar imágenes ni escribir en el repositorio. |
| No hay puertos de entrada | El runner se conecta hacia afuera y pregunta por trabajos; la máquina no expone nada a Internet. PostgreSQL solo escucha en `127.0.0.1`. |
| El runner no despliega cualquier cosa | Verifica la firma: solo imágenes construidas por `cd.yml` de este repositorio. |
| El runner está aislado del sistema principal | Corre en WSL2 (una VM ligera), con un usuario sin privilegios propios del runner y en su propia carpeta. |
| Contribuidores externos | *Require approval for all external contributors* para workflows de forks. |

Riesgo que **acepto** y anoto: el usuario del runner pertenece al grupo `docker`, que equivale a root dentro de WSL. Para un taller es razonable; en un servidor real usaría Docker *rootless*, un runner efímero (`--ephemeral`, uno nuevo por job) y una máquina dedicada solo a desplegar.

**En el proyecto del curso**, si se despliega en la nube en lugar de en una máquina del equipo, no hace falta un runner propio y el riesgo desaparece: el despliegue se hace desde un job en `ubuntu-latest`, con las credenciales de la nube como secretos del environment, y se documenta la decisión en un ADR como ADR-002.

## 5. ¿Qué tendrían que cambiar para pasar de despliegue continuo a entrega continua?

Casi nada del código; es una **decisión de proceso** que GitHub ya soporta:

1. En *Settings → Environments → produccion* activar **Required reviewers** y agregar a la persona responsable (y, opcionalmente, un *wait timer*). Desde ese momento, el job **Desplegar y verificar** se detiene en *Waiting for review* después de publicar la imagen, y solo continúa cuando alguien lo aprueba.
2. Opcionalmente, crear un environment **`pruebas`** sin aprobación, donde se despliegue y se ejecute la prueba de carga automáticamente, y dejar `produccion` con aprobación. Así cada cambio queda **listo y verificado** para producción, y una persona decide **cuándo** desplegarlo.
3. Ajustar la regla de qué se promueve a producción: solo los tags `vX.Y.Z`, y que `main` vaya solo a `pruebas`.

Lo importante es que **no se elimina ninguna verificación**: la imagen sigue construida, escaneada, firmada y probada. Lo único que cambia es quién aprieta el botón final. En el proyecto del curso la entrega continua tiene sentido cerca de una demostración o de una entrega: conviene elegir el momento del despliegue en lugar de que cualquier merge cambie el sistema justo antes de presentarlo.

Las métricas DORA lo reflejarían: aumentaría el **tiempo de espera de los cambios**, porque incluye el tiempo que el despliegue espera la aprobación.

## 6. ¿Qué ataque evita la verificación de la firma que no evita el escaneo de la imagen?

La **sustitución o suplantación de la imagen en el registro**: alguien con una credencial filtrada de GHCR (un token personal con `write:packages`) sube una imagen **construida por él** con una etiqueta que parece legítima (`sha-manual`, o incluso sobrescribiendo `1.1.0`). Esa imagen puede tener exactamente la misma base y las mismas librerías que una buena, más una puerta trasera en el código, por ejemplo un usuario administrador fijo o el envío de las credenciales a un servidor externo.

- El **escaneo de imagen** la aprobaría: busca CVE **conocidos** en paquetes conocidos. Una puerta trasera nueva en código propio no es un CVE, y la imagen no tiene ninguna vulnerabilidad publicada.
- La **verificación de la firma** la rechaza: no le importa *qué* tiene la imagen, sino **quién la construyó**. Solo pasa una imagen cuyo digest firmó `cd.yml` de este repositorio desde `main` o un tag, después de pasar todos los controles. Una imagen subida a mano no tiene esa firma, y no se puede falsificar sin el token OIDC de un job de este workflow.

Lo comprobé de dos formas. En el ejercicio 6 subí a GHCR una imagen `sha-manual` construida en mi máquina con el mismo código: la reversión manual a esa etiqueta falló con `Error: no signatures found` → `FIRMA NO VÁLIDA … No se despliega`, y producción no cambió ([ejecución 40777498411](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40777498411/job/123130475534)). Y con la verificación local, la misma imagen buena da `Firma válida` para `Majo7-613/DYAS-DevSecOps` y `FIRMA NO VÁLIDA` si se exige que venga del repositorio del profesor. Y como el despliegue usa el **digest** verificado (`imagen:tag@sha256:...`), cerrar esta puerta también resuelve un problema que vi en este taller: las etiquetas se pueden sobrescribir (le pasó a `1.1.0` y a `sha-b4e3e12`), pero el digest no.

El escaneo responde "¿esta imagen tiene vulnerabilidades conocidas?" y la firma responde "¿esta imagen es la que construyó mi pipeline?". Son preguntas distintas y hacen falta las dos.

## Lo que me llevo

- **Un control que no se probó en rojo no está demostrado.** Los cuatro PRs bloqueados mostraron que los controles detienen el pipeline. Y el primer intento del ejercicio 2, que **no** se bloqueó, me enseñó más sobre Gitleaks que todos los que sí fallaron.
- **Cada control ve una sola cosa.** El ejercicio 5 pasó las pruebas, la arquitectura y los cuatro controles de seguridad, y solo lo detuvo la prueba de carga contra el entorno real. El ejercicio 7 pasó todo hasta que escribí la regla que faltaba. El pipeline solo protege lo que alguien convirtió en prueba.
- **Verificar la versión, no solo el estado.** La reversión "a `1.1.0`" terminó en verde y no volvió a la versión que yo creía. Sin `/actuator/info` y sin leer el log, la habría dado por buena.
- **Los umbrales viven en el repositorio.** Nunca tuve que relajar uno para avanzar. Cuando algo falló, la respuesta fue entender y corregir la causa (borrar la rama con el secreto, esperar la caché de Trivy), no bajar el umbral.
- **Para el proyecto del curso**, las tres acciones más valiosas serían: fijar las versiones de las dependencias y de la imagen base y activar Dependabot; sacar todos los secretos a variables de entorno y correr Gitleaks sobre todo el historial; y escribir como prueba automática (ArchUnit, import-linter o dependency-cruiser) la regla más importante del ADR de arquitectura, para que deje de depender solo de la revisión humana.
