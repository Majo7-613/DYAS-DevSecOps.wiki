# Controles de seguridad

Los cuatro controles corren en cada Pull Request y en cada push a `main`, y cada uno es un check obligatorio del ruleset. Para demostrar que **detienen** el pipeline, y no solo reportan, abrí un Pull Request por control con un problema introducido a propósito. Ninguno se fusionó.

| Control | Herramienta | Analiza | Umbral | Pull Request bloqueado |
|---|---|---|---|---|
| SCA | Trivy (`fs`) + Dependabot | Librerías de terceros y sus versiones | HIGH o CRITICAL con corrección | [#5](https://github.com/Majo7-613/DYAS-DevSecOps/pull/5) |
| Secretos | Gitleaks | Todo el historial de Git | 1 secreto | [#6](https://github.com/Majo7-613/DYAS-DevSecOps/pull/6) |
| SAST | CodeQL | El código fuente propio | Severidad ≥ 7.0 sin tratar | [#8](https://github.com/Majo7-613/DYAS-DevSecOps/pull/8) |
| Imagen | Trivy (`image`) | SO y librerías dentro de la imagen | CRITICAL con corrección | [#5](https://github.com/Majo7-613/DYAS-DevSecOps/pull/5) (mismo hallazgo) |

## Ejercicio 1: dependencia con una vulnerabilidad conocida ([PR #5](https://github.com/Majo7-613/DYAS-DevSecOps/pull/5))

**Cambio:** agregar `org.apache.commons:commons-text:1.9` al `pom.xml`.

**Falla:** SCA (dependencias con Trivy) e Imagen Docker y escaneo (Trivy).

SCA ([job](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40596528070/job/122513741061)):

```text
Total: 1 (HIGH: 0, CRITICAL: 1)
│ org.apache.commons:commons-text │ CVE-2022-42889 │ CRITICAL │ fixed  │ 1.9               │ 1.10.0        │ apache-commons-text: variable interpolation RCE │
```

Imagen ([job](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40596528070/job/122514319494)):

```text
│ app/app.jar                │  jar   │        1        │
Total: 1 (CRITICAL: 1)
│ org.apache.commons:commons-text (app.jar) │ CVE-2022-42889 │ CRITICAL │ fixed  │ 1.9               │ 1.10.0        │ apache-commons-text: variable interpolation RCE │
```

**Explicación del hallazgo:** [CVE-2022-42889](https://nvd.nist.gov/vuln/detail/CVE-2022-42889) (*Text4Shell*). `StringSubstitutor` de commons-text 1.5–1.9 interpreta por defecto prefijos como `${script:...}`, `${dns:...}` y `${url:...}`; si un texto que controla un usuario llega a esa interpolación, el atacante puede **ejecutar código en el servidor**. La versión 1.10.0 desactiva esos prefijos por defecto. Como hay corrección disponible y la severidad es CRITICAL, supera los umbrales de los dos controles.

**Por qué fallan los dos jobs:** SCA lo encuentra en el `pom.xml` (lo que declaro), y el escaneo de imagen lo encuentra dentro de `app.jar` en la imagen (lo que realmente se ejecuta). Es el mismo hallazgo visto desde dos lugares; los otros tres checks pasaron.

**Corrección:** no usar la versión vulnerable (cerrado sin fusionar). Si la librería hiciera falta, se agregaría la 1.10.0 o superior.

## Ejercicio 2: una llave en un archivo de configuración ([PR #6](https://github.com/Majo7-613/DYAS-DevSecOps/pull/6))

**Cambio:** agregar `notificaciones.api-key=<32 caracteres aleatorios>` a `application.properties`. La llave es inventada y generada en mi máquina.

**Falla:** Secretos (Gitleaks), en el commit que agrega la llave ([ejecución 40597521413](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40597521413), commit `d38a3be`) y también en el commit que la borra ([ejecución 40597987014](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40597987014/job/122518670610), commit `55e9982`). Log de esta última:

```text
RuleID:      generic-api-key
File:        src/main/resources/application.properties
Commit:      d38a3bec36ffbf42bfe7848834a6a4965740b2e6
...
10:51PM INF 18 commits scanned.
...
10:51PM WRN leaks found: 1
```

**El secreto sigue en el historial:** en el commit `55e9982` borré la línea, así que el archivo de la rama quedó idéntico al de `main`. Gitleaks **siguió fallando** y señalando el commit anterior, `d38a3be` (log de arriba). Borrar la línea no elimina el secreto: cualquiera que clone el repositorio puede verlo con `git show d38a3be`. Con una llave real habría que **rotarla** (invalidarla en el proveedor y generar otra) y, si se quiere limpiar el repositorio, reescribir el historial (`git filter-repo`) y forzar el push, lo que también obliga a todos a volver a clonar.

### Algo que no esperaba: la primera llave no se detectó

Mi primer intento usó `openssl rand -hex 16`, como sugiere el README, y [los cinco checks pasaron](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40596597173). Investigué en local:

- con esa línea sola en un archivo, Gitleaks **no** la marcaba;
- con otra llave hexadecimal aleatoria, **sí** la marcaba.

La regla `generic-api-key` de la configuración por defecto de Gitleaks exige una **entropía de Shannon ≥ 3.5** para no llenar el reporte de falsos positivos. Un valor hexadecimal solo usa 16 símbolos (entropía máxima 4.0), y esa llave concreta repetía tanto algunos caracteres (13 distintos en 32) que quedó por debajo del umbral. Lo medí calculando la entropía de Shannon de las dos llaves: la hexadecimal que no se detectó tiene **3,468** bits por carácter (menos de 3,5) y la alfanumérica del commit `d38a3be`, que sí se detectó, tiene **4,453**.

**Conclusión:** la detección de secretos genéricos es **heurística**: un secreto real de baja entropía puede pasar. Por eso no basta con Gitleaks: los secretos se mantienen fuera del código por diseño (variables de entorno y GitHub Secrets) y la revisión humana del Pull Request sigue siendo necesaria.

### Un efecto que no esperaba: Gitleaks revisa todas las ramas

Mientras la rama `ejercicio-2-secretos` existió en GitHub, fallaron también:

- el job de secretos del [PR #9](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40597970547/job/122518615088) (que no tenía nada que ver con secretos);
- **el CD de `main`** al fusionar el PR #4 ([ejecución 40599198908](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40599198908)). Descargué el artefacto `reporte-secretos` y el hallazgo era el commit `d38a3be` de la rama del ejercicio.

La causa es que el checkout con `fetch-depth: 0` descarga **todas las ramas** del repositorio, y Gitleaks revisa los commits de todas ellas, no solo los de la rama que se está construyendo: el reporte del CD de `main` señaló `d38a3be`, un commit que solo existía en la rama del ejercicio. Es el comportamiento correcto: un secreto subido a cualquier rama de un repositorio público ya está expuesto, aunque nunca llegue a `main`. La solución fue la que pide el taller: cerrar el PR sin fusionar y **borrar la rama**. Después [volví a ejecutar el CD](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40599218703) y pasó en verde. (El PR cerrado conserva su evidencia en `refs/pull/6/head`, que el checkout no descarga.)

## Ejercicio 4: un hallazgo de SAST sin tratar ([PR #8](https://github.com/Majo7-613/DYAS-DevSecOps/pull/8))

**Cambio:** borrar de `.github/codeql/excepciones-sast.txt` la línea del hallazgo H-01.

**Falla:** [SAST (CodeQL)](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40596548665/job/122513804751).

```text
==> Hallazgos de SAST con severidad >= 7.0
  [PENDIENTE] 8.8 java/spring-disabled-csrf-protection src/main/java/edu/unisabana/dyas/reservas/configuracion/SeguridadConfig.java:47 CSRF vulnerability due to protection being disabled.
==> 1 hallazgo(s) altos o críticos, 1 sin tratar
QUALITY GATE DE SAST FALLIDO: corrija los hallazgos o regístrelos en docs/seguridad.md
```

**Explicación del hallazgo:** CodeQL detecta que `SeguridadConfig` desactiva la protección CSRF de Spring Security (severidad 8.8). En una aplicación con sesión por cookies, eso permitiría que otro sitio hiciera que el navegador de un gestor enviara peticiones con su sesión. En este servicio está registrado como **riesgo aceptado** (H-01 de `docs/seguridad.md`), porque:

- la API es sin estado (`SessionCreationPolicy.STATELESS`) y no usa cookies;
- solo acepta `application/json`, que un formulario de otro sitio no puede enviar sin una petición previa de CORS, y CORS no está habilitado.

**Lo que muestra el ejercicio:** la excepción no es un "apagar el control". Solo vale si está en el archivo de excepciones **y** registrada con su justificación en `docs/seguridad.md`; quitar el registro sin corregir el código deja el pipeline en rojo. Y como el archivo de excepciones está versionado, cualquier excepción nueva aparece en el diff de un Pull Request y pasa por revisión.

## Ejercicio 3 (arquitectura)

El bloqueo por ArchUnit ([PR #7](https://github.com/Majo7-613/DYAS-DevSecOps/pull/7)) está explicado en [Arquitectura verificada](Arquitectura-verificada).

## Resumen de los bloqueos

| PR | Build | SAST | SCA | Secretos | Imagen |
|---|---|---|---|---|---|
| [#5](https://github.com/Majo7-613/DYAS-DevSecOps/pull/5) Ejercicio 1 | ✅ | ✅ | ❌ | ✅ | ❌ |
| [#6](https://github.com/Majo7-613/DYAS-DevSecOps/pull/6) Ejercicio 2 | ✅ | ✅ | ✅ | ❌ | ✅ |
| [#7](https://github.com/Majo7-613/DYAS-DevSecOps/pull/7) Ejercicio 3 | ❌ | ✅ | ✅ | ✅ | ⏭️ |
| [#8](https://github.com/Majo7-613/DYAS-DevSecOps/pull/8) Ejercicio 4 | ✅ | ❌ | ✅ | ✅ | ✅ |

Cada Pull Request falla **solo** en el control que corresponde a su problema: los controles son independientes y el mensaje de cada uno apunta a la causa.

## Dependabot

Activado con la API de GitHub (se ve en *Settings → Advanced Security*):

- **Dependabot alerts**: activo.
- **Dependabot security updates**: activo.
- **Actualizaciones de versión**: `.github/dependabot.yml` (Maven, Docker, Docker Compose y GitHub Actions, cada semana).

Apenas subí el repositorio, Dependabot abrió tres Pull Requests y los cinco controles corrieron sobre cada uno:

| PR | Propuesta | Decisión |
|---|---|---|
| [#3](https://github.com/Majo7-613/DYAS-DevSecOps/pull/3) | Spring Boot 4.1.1 → 4.1.2 | Candidata a fusionar: es un parche. Antes hay que revisar si ya trae Tomcat ≥ 11.0.26 y Jackson ≥ 3.1.7; si es así, se borran las versiones fijadas por H-03 y H-04. |
| [#2](https://github.com/Majo7-613/DYAS-DevSecOps/pull/2) | `eclipse-temurin` 21 → 24 (imagen de ejecución) | No se fusiona: cambia la versión de Java (de una LTS a una no LTS) y eso es una decisión de arquitectura, no una actualización de parche. |
| [#1](https://github.com/Majo7-613/DYAS-DevSecOps/pull/1) | `maven:3.9-eclipse-temurin-21` → `-26` (imagen de construcción) | Igual que #2. Para evitar estas propuestas se puede agregar un `ignore` de versiones mayores de Java en `dependabot.yml`. |

Que pasen los checks no significa que haya que fusionar: el pipeline verifica que el cambio es seguro, pero no si tiene sentido para el proyecto.

## Registro de hallazgos

El registro completo (H-01 a H-09: corregidos, falsos positivos y riesgos aceptados) y el modelo STRIDE están en [`docs/seguridad.md`](https://github.com/Majo7-613/DYAS-DevSecOps/blob/main/docs/seguridad.md). No agregué excepciones nuevas ni relajé ningún umbral: `.trivyignore` sigue vacío y `excepciones-sast.txt` solo tiene H-01.
