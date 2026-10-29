# Arquitectura verificada

La arquitectura hexagonal (ADR-001) y el SLO no se quedan en un documento: los dos están escritos como pruebas automáticas que detienen el pipeline.

## Reglas de ArchUnit (funciones de aptitud)

`src/test/java/edu/unisabana/dyas/reservas/ArquitecturaTest.java` corre como un paso propio del job **Build, pruebas, cobertura y arquitectura** (`mvn test -Dtest=ArquitecturaTest`), antes de las demás pruebas.

| # | Regla | Qué protege | Atributo de calidad |
|---|---|---|---|
| 1 | `dominioNoDependeDeCapasExternas` | El dominio no conoce `aplicacion`, `adaptadores` ni `configuracion`. | Modificabilidad |
| 2 | `dominioNoDependeDeFrameworks` | El dominio no usa Spring, JPA, Hibernate, Bean Validation ni Jackson. | Modificabilidad, testabilidad |
| 3 | `aplicacionSoloDependeDelDominioYDeSusPuertos` | Los casos de uso solo hablan con el exterior por puertos. | Modificabilidad |
| 4 | `adaptadoresAisladosEntreSi` | `onionArchitecture`: los adaptadores dependen hacia adentro y no se conocen entre sí. | Modificabilidad |
| 5 | `dominioNoAccedeARedNiBaseDeDatos` | El dominio no usa `java.net` ni `java.sql`. **La agregué yo** a partir del ejercicio 7 ([PR #10](https://github.com/Majo7-613/DYAS-DevSecOps/pull/10)). | Modificabilidad, disponibilidad |

### Ejecución en verde

```text
$ mvn -B test -Dtest=ArquitecturaTest -Dsurefire.failIfNoSpecifiedTests=false
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

En GitHub: cualquier ejecución de `main`, por ejemplo [el job de build del CD de la versión 1.1.0](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40600721038).

### Ejecución en rojo: ejercicio 3 ([PR #7](https://github.com/Majo7-613/DYAS-DevSecOps/pull/7))

Reemplacé en `Reserva.nueva(...)` la validación de `registradaPor` por `org.springframework.util.StringUtils.hasText(...)`. El código compila y las pruebas de negocio pasan (el comportamiento es idéntico; lo comprobé, ver más abajo), pero el job falla ([log](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40596541188/job/122513782833)):

```text
[ERROR] Tests run: 4, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 1.802 s <<< FAILURE! -- in edu.unisabana.dyas.reservas.ArquitecturaTest
Architecture Violation [Priority: MEDIUM] - Rule 'no classes that reside in a package '..dominio..' should depend on classes that reside in any package ['org.springframework..', 'jakarta.persistence..', 'org.hibernate..', 'jakarta.validation..', 'tools.jackson..', 'com.fasterxml.jackson..'], because las reglas de negocio deben poder probarse y reutilizarse sin Spring ni JPA' was violated (1 times):
Method <edu.unisabana.dyas.reservas.dominio.Reserva.nueva(java.lang.String, java.lang.String, java.time.LocalDate, java.time.LocalTime, java.time.LocalTime, java.lang.String, java.time.LocalDate)> calls method <org.springframework.util.StringUtils.hasText(java.lang.String)> in (Reserva.java:62)
```

El job **Imagen** se omitió (*skipped*) porque depende del build: una imagen con una arquitectura rota ni siquiera se construye.

En GitHub las pruebas de negocio no llegaron a ejecutarse, porque el paso *Reglas de arquitectura* va antes y detuvo el job. Para comprobar que el comportamiento no cambió, apliqué el mismo cambio en una copia local y corrí todas las pruebas excepto `ArquitecturaTest`:

```text
$ mvn -B test -Dtest='!ArquitecturaTest' -Dsurefire.failIfNoSpecifiedTests=false
[INFO] Tests run: 60, Failures: 0, Errors: 0, Skipped: 0
$ mvn -B test -Dtest=ArquitecturaTest
[ERROR] Tests run: 5, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 16.63 s <<< FAILURE! -- in edu.unisabana.dyas.reservas.ArquitecturaTest
```

**Corrección:** el PR se cerró sin fusionar, así que `main` nunca tuvo la violación, y el job de build (que incluye las reglas de arquitectura) terminó en verde en todas las ejecuciones de CD de `main` que llegaron a correr (la de #10 se canceló antes de empezar). La forma correcta de hacer el cambio es la que ya existe: Java estándar (`registradaPor == null || registradaPor.isBlank()`).

**Lo que muestra:** las pruebas de negocio no podían detectar este problema, porque el comportamiento no cambió. Lo que cambió es una propiedad estructural (de qué depende el dominio), y eso solo lo ve una función de aptitud.

### Una regla que faltaba: ejercicio 7 ([PR #9](https://github.com/Majo7-613/DYAS-DevSecOps/pull/9))

Simulé el cambio que propondría un asistente de código que no leyó `AGENTS.md`: validar la sala contra el catálogo de la biblioteca haciendo una petición HTTP **desde la clase `Reserva`**, con `java.net.http.HttpClient`.

| Commit | Reglas | Resultado |
|---|---|---|
| `c5fae71`: `Reserva.salaExisteEnCatalogo(...)` con `HttpClient` | 4 reglas originales | ✅ [verde](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40597075356): **ninguna regla falla** |
| `8eb56b8`: agrega `dominioNoAccedeARedNiBaseDeDatos` | 5 reglas | ❌ [rojo](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40597970547/job/122518615243) |

```text
[ERROR] Tests run: 5, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 2.524 s <<< FAILURE! -- in edu.unisabana.dyas.reservas.ArquitecturaTest
Architecture Violation [Priority: MEDIUM] - Rule 'no classes that reside in a package '..dominio..' should depend on classes that reside in any package ['java.net..', 'java.sql..'], because el acceso a servicios externos y a datos va detrás de un puerto de aplicacion.puertos.salida' was violated (8 times):
Method <edu.unisabana.dyas.reservas.dominio.Reserva.salaExisteEnCatalogo(java.lang.String, java.lang.String)> calls method <java.net.URI.create(java.lang.String)> in (Reserva.java:76)
Method <edu.unisabana.dyas.reservas.dominio.Reserva.salaExisteEnCatalogo(java.lang.String, java.lang.String)> calls method <java.net.http.HttpClient.newHttpClient()> in (Reserva.java:78)
...
```

La regla encontró 8 dependencias de `Reserva` hacia `java.net`; arriba están las dos primeras.

La regla 2 prohibía *frameworks*, pero el cliente HTTP viene en el JDK: el dominio quedó acoplado a la red (y a su disponibilidad y latencia) sin que nada fallara. El pipeline solo detecta lo que alguien escribió como prueba. La regla nueva llegó a `main` en el [PR #10](https://github.com/Majo7-613/DYAS-DevSecOps/pull/10), junto con la actualización de `AGENTS.md`, para que los asistentes de código también la conozcan **antes** de proponer el cambio. El diseño correcto es un puerto `CatalogoSalas` en `aplicacion.puertos.salida` con su adaptador.

*(En la ejecución del commit `8eb56b8` también falló Gitleaks: en ese momento existía la rama del ejercicio 2 con su secreto. Lo explico en [Controles de seguridad](Controles-de-seguridad#un-efecto-que-no-esperaba-gitleaks-revisa-todas-las-ramas).)*

## SLO con k6

**SLO:** el 95 % de las peticiones responde en menos de 500 ms y menos del 1 % falla. Está en `perf/slo.js` como `thresholds`:

```js
thresholds: {
  http_req_duration: ['p(95)<500'],
  http_req_failed: ['rate<0.01'],
  checks: ['rate>0.99'],
},
```

La carga es de 20 iteraciones por segundo durante 30 segundos (`constant-arrival-rate`): en promedio 4 de cada 5 iteraciones consultan reservas del día y 1 de cada 5 crea y cancela una reserva (`Math.random() < 0.2`), con los usuarios GESTOR y CONSULTA del environment. Corre en el paso **Prueba de carga del SLO (k6)** del job **Desplegar y verificar**, **contra el sistema ya desplegado en el runner**, y su resumen se publica como el artefacto **`reporte-slo`**.

### Ejecuciones contra el entorno desplegado

| Despliegue | p95 | Errores | Resultado | Evidencia |
|---|---|---|---|---|
| `1.1.0+sha.b4e3e12` (merge de #11) | 25 ms | 0 % | ✅ | [job](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40599218703/job/122526178365) · artefacto `reporte-slo` |
| `1.1.0+sha.b4e3e12` (tag `v1.1.0`, mismo commit construido otra vez) | 26 ms | 0 % | ✅ | [job](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40600721038/job/122529913642) · artefacto `reporte-slo` |
| `1.1.0+sha.8cffa0f` (ejercicio 5, demora de 600 ms) | **620 ms** | 0 % | ❌ → reversión automática | [job](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40604889597/job/122543631054) · artefacto `reporte-slo` |
| `1.1.0+sha.af08e97` (revert del ejercicio 5) | 30 ms | 0 % | ✅ | [job](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40604898282/job/122546153790) · artefacto `reporte-slo` |

Salida del despliegue en verde de #13 ([job](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40604898282/job/122546153790)):

```text
  █ THRESHOLDS
    checks
    ✓ 'rate>0.99' rate=100.00%
    http_req_duration
    ✓ 'p(95)<500' p(95)=30.41ms
    http_req_failed
    ✓ 'rate<0.01' rate=0.00%
  █ TOTAL RESULTS
    checks_succeeded...: 100.00% 826 out of 826
    ✓ consulta responde 200
    ✓ crear responde 201 o 409
    ✓ cancelar responde 200
    http_req_failed................: 0.00%  0 out of 826
    http_reqs......................: 826    26.599329/s
    iterations.....................: 600    19.321547/s
```

Salida del ejercicio 5, SLO incumplido ([job](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40604889597/job/122543631054)):

```text
    ✗ 'p(95)<500' p(95)=619.98ms
    http_req_duration..............: avg=456.44ms min=9.23ms   med=610.23ms max=1.67s    p(90)=616.25ms p(95)=619.98ms
time="2026-10-27T23:57:40Z" level=error msg="thresholds on metrics 'http_req_duration' have been crossed"
```

Lo interesante del ejercicio 5 es que **ninguna prueba ni ningún control de seguridad lo detectó**: el [PR #12](https://github.com/Majo7-613/DYAS-DevSecOps/pull/12) tuvo los cinco checks en verde. La prueba de humo también pasó, porque el servicio respondía bien, solo que lento. El único control que mide el atributo de rendimiento es la prueba de carga contra el entorno real. El detalle de la reversión está en [Reversión](Reversion).

En local, antes de configurar GitHub, la misma prueba dio p95 = 37,22 ms (`scripts/slo.sh` contra `docker compose`).

## Trazabilidad

| Reto | Atributo | Decisión | Prueba | Etapa | Umbral |
|---|---|---|---|---|---|
| Responder las consultas en semana de parciales | Rendimiento | Consulta por día con índice; servicio sin estado | `perf/slo.js` | `desplegar` → Prueba de carga del SLO | p95 ≥ 500 ms o errores ≥ 1 % |
| Cambiar la base de datos sin tocar las reglas de negocio | Modificabilidad | Hexagonal: puerto `RepositorioReservas` | `ArquitecturaTest` (reglas 1–4) | `build-pruebas` → Reglas de arquitectura | Una dependencia prohibida |
| Que el dominio no dependa de servicios externos | Modificabilidad, disponibilidad | Acceso externo solo por puertos de salida | `ArquitecturaTest` (regla 5) | `build-pruebas` → Reglas de arquitectura | El dominio usa `java.net` o `java.sql` |
| No permitir dos reservas cruzadas | Integridad | Regla `seCruzaCon` en el dominio | `ReservaTest`, `ServicioReservasTest`, `ReservasApiIT` | `build-pruebas` → Pruebas | Falla una prueba o cobertura del dominio < 80 % |
| Solo el personal autorizado modifica reservas | Seguridad | HTTP Basic + roles GESTOR y CONSULTA | `ReservaControllerTest`, `smoke-test.sh` | `build-pruebas` y `desplegar` | Sin credenciales no responde 401, o CONSULTA puede crear |
