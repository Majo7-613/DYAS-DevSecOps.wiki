# Taller de DevSecOps y Despliegue Continuo

**Curso:** Diseño y Arquitectura de Software – Universidad de La Sabana, 2026

| Integrante | Correo institucional |
|---|---|
| María José Almanza Caviedes | mariaalmca@unisabana.edu.co |

**Repositorio:** https://github.com/Majo7-613/DYAS-DevSecOps
**Pipeline:** [![CD](https://github.com/Majo7-613/DYAS-DevSecOps/actions/workflows/cd.yml/badge.svg)](https://github.com/Majo7-613/DYAS-DevSecOps/actions/workflows/cd.yml) [![CI](https://github.com/Majo7-613/DYAS-DevSecOps/actions/workflows/ci.yml/badge.svg)](https://github.com/Majo7-613/DYAS-DevSecOps/actions/workflows/ci.yml)
**Imagen:** [`ghcr.io/majo7-613/dyas-devsecops`](https://github.com/users/Majo7-613/packages/container/package/dyas-devsecops)
**Sistema desplegado:** `http://localhost:8090` en la máquina del runner autohospedado (WSL2 con Ubuntu)

## Propósito del taller

El objetivo es que un cambio solo llegue a producción si demuestra que **conserva los atributos de calidad del sistema**: compila, pasa las pruebas, respeta la arquitectura hexagonal, no introduce vulnerabilidades conocidas ni secretos, fue construido y firmado por el propio pipeline y, ya desplegado, pasa la prueba de humo y cumple el SLO. Si algo de eso falla después de desplegar, el pipeline vuelve solo a la versión anterior.

El sistema es una API REST de reservas de salas de estudio (Java 21, Spring Boot 4.1, PostgreSQL) con arquitectura hexagonal.

## Resumen de la entrega

| Entregable | Estado | Evidencia |
|---|---|---|
| `mvn -B verify` en verde y `docker compose up -d --build` desde cero | ✅ | [El pipeline](El-pipeline#ejecuci%C3%B3n-en-local) |
| `ci.yml` con los cinco jobs, reportes como artefactos | ✅ | [El pipeline](El-pipeline) |
| Ruleset de `main` (Pull Request, 1 aprobación, 5 checks) | ✅ | [El pipeline](El-pipeline#protecci%C3%B3n-de-main) |
| Violación de ArchUnit detectada y corregida | ✅ | [Arquitectura verificada](Arquitectura-verificada) |
| SLO con k6 contra el entorno desplegado, con su reporte | ✅ | [Arquitectura verificada](Arquitectura-verificada#slo-con-k6) |
| Pull Requests bloqueados por SCA, secretos y SAST | ✅ | [Controles de seguridad](Controles-de-seguridad) |
| Dependabot activo | ✅ | [Controles de seguridad](Controles-de-seguridad#dependabot) |
| Imagen en GHCR con versión y SHA, runner, environment, despliegue en verde | ✅ | [Despliegue](Despliegue) |
| Tag `v1.1.0` publicado y desplegado | ✅ | [Despliegue](Despliegue#versi%C3%B3n-110) |
| Reversión automática y manual con la prueba de humo en verde | ✅ | [Reversión](Reversion) |
| Firma, SBOM, ejercicios 6 y 7 y métricas DORA (opcional) | ✅ | [Cadena de suministro y desempeño](Cadena-de-suministro-y-desempeno) |
| Reflexión final (conectada con AsisTec) | ✅ | [Reflexión final](Reflexion-final) |

> **Sobre la evidencia:** los logs de este Wiki están recortados a las líneas relevantes (`...` marca lo que se omitió). Los bloques que vienen de GitHub Actions llevan al lado el enlace a la ejecución, donde está el log completo. Los que no tienen enlace son ejecuciones en mi computador, y así lo indica el texto que los acompaña.

## Páginas

1. [El pipeline](El-pipeline)
2. [Arquitectura verificada](Arquitectura-verificada)
3. [Controles de seguridad](Controles-de-seguridad)
4. [Despliegue](Despliegue)
5. [Reversión](Reversion)
6. [Cadena de suministro y desempeño](Cadena-de-suministro-y-desempeno)
7. [Reflexión final](Reflexion-final)

## Línea de tiempo de la entrega

| Pull Request | Qué hizo | Resultado |
|---|---|---|
| [#4](https://github.com/Majo7-613/DYAS-DevSecOps/pull/4) | Integrantes, badges y enlace al Wiki | Fusionado; su CD falló en Gitleaks por la rama del ejercicio 2 y no desplegó ([explicación](Controles-de-seguridad#un-efecto-que-no-esperaba-gitleaks-revisa-todas-las-ramas)) |
| [#5](https://github.com/Majo7-613/DYAS-DevSecOps/pull/5) | Ejercicio 1: `commons-text 1.9` | Bloqueado por SCA e Imagen; cerrado |
| [#6](https://github.com/Majo7-613/DYAS-DevSecOps/pull/6) | Ejercicio 2: llave en `application.properties` | Bloqueado por Secretos; cerrado |
| [#7](https://github.com/Majo7-613/DYAS-DevSecOps/pull/7) | Ejercicio 3: Spring dentro del dominio | Bloqueado por ArchUnit; cerrado |
| [#8](https://github.com/Majo7-613/DYAS-DevSecOps/pull/8) | Ejercicio 4: hallazgo de SAST sin tratar | Bloqueado por SAST; cerrado |
| [#9](https://github.com/Majo7-613/DYAS-DevSecOps/pull/9) | Ejercicio 7: HTTP dentro del dominio | Verde con 4 reglas, rojo con la regla nueva; cerrado |
| [#10](https://github.com/Majo7-613/DYAS-DevSecOps/pull/10) | Regla 5 de ArchUnit (`java.net`, `java.sql`) | Fusionado; su CD se canceló porque el de #11 lo reemplazó en la cola |
| [#11](https://github.com/Majo7-613/DYAS-DevSecOps/pull/11) | Versión 1.1.0 y `CHANGELOG.md` | Fusionado; **primer despliegue en el runner** (`1.1.0+sha.b4e3e12`) y tag `v1.1.0` |
| [#12](https://github.com/Majo7-613/DYAS-DevSecOps/pull/12) | Ejercicio 5: demora de 600 ms | Fusionado; el SLO falla y se revierte solo |
| [#13](https://github.com/Majo7-613/DYAS-DevSecOps/pull/13) | `git revert` del ejercicio 5 | Fusionado; despliegue en verde |
| [#14](https://github.com/Majo7-613/DYAS-DevSecOps/pull/14) | Corrección del `CHANGELOG.md` | Fusionado; despliegue en verde (`1.1.0+sha.43b8bb9`, versión final en producción) |
