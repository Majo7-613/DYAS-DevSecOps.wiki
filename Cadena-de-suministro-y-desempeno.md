# Cadena de suministro y desempeño

*Sección opcional de la entrega.*

## Firma de la imagen (Sigstore cosign, sin llaves)

El job **Publicar la imagen en GHCR** firma el **digest** de la imagen con un certificado de corta duración que Sigstore emite a partir del token OIDC del workflow. No hay una llave privada que guardar o que se pueda filtrar: el certificado dice *qué workflow, de qué repositorio y desde qué rama o tag* firmó. Antes de desplegar, `scripts/verificar-firma.sh` exige que esa identidad sea `cd.yml` de **este** repositorio, desde `main` o desde un tag `vX.Y.Z`.

En cada despliegue y en cada reversión manual el log muestra `==> Firma válida: ...@sha256:...` (ver [Despliegue](Despliegue) y [Reversión](Reversion)).

### Verificación desde mi máquina (paso 11)

```text
$ export GITHUB_REPOSITORY=Majo7-613/DYAS-DevSecOps
$ scripts/verificar-firma.sh ghcr.io/majo7-613/dyas-devsecops:sha-af08e97
==> Firma válida: ghcr.io/majo7-613/dyas-devsecops@sha256:009ed1d16066...
ghcr.io/majo7-613/dyas-devsecops:sha-af08e97@sha256:009ed1d16066...
```

La misma imagen, verificada como si debiera venir del repositorio del profesor:

```text
$ GITHUB_REPOSITORY=CesarAVegaF312/DYAS-DevSecOps scripts/verificar-firma.sh ghcr.io/majo7-613/dyas-devsecops:sha-af08e97
FIRMA NO VÁLIDA: ghcr.io/majo7-613/dyas-devsecops:sha-af08e97 no fue firmada por el workflow cd.yml de CesarAVegaF312/DYAS-DevSecOps. No se despliega.
```

La imagen está firmada, pero **no por quien se esperaba**. La verificación no pregunta "¿tiene firma?", sino "¿la firmó mi pipeline?".

### SBOM firmado

```text
$ docker run --rm ghcr.io/sigstore/cosign/cosign:v3.1.3 verify-attestation --type cyclonedx \
    --certificate-identity-regexp "^https://github\.com/Majo7-613/DYAS-DevSecOps/" \
    --certificate-oidc-issuer https://token.actions.githubusercontent.com \
    ghcr.io/majo7-613/dyas-devsecops:sha-af08e97 > /dev/null && echo "SBOM firmado por el pipeline"
  - The cosign claims were validated
  - Existence of the claims in the transparency log was verified offline
  - The code-signing certificate was verified using trusted certificate authority certificates
SBOM firmado por el pipeline
```

## SBOM

Cada imagen publicada tiene su SBOM CycloneDX como artefacto (`sbom-imagen`) y como atestación firmada adjunta a la imagen. En local:

```text
$ scripts/sbom.sh reservas:local
==> SBOM en reportes/sbom-imagen.cdx.json: 223 componentes (85 librerías Java, 136 paquetes del sistema operativo)
$ grep -o '"purl": *"pkg:maven/org.apache.tomcat.embed/tomcat-embed-core@[^"]*' reportes/sbom-imagen.cdx.json
"purl": "pkg:maven/org.apache.tomcat.embed/tomcat-embed-core@11.0.26
```

Tomcat 11.0.26 es la versión que fija el `pom.xml` por el hallazgo H-03, no la 11.0.24 que trae Spring Boot 4.1.1. Si mañana se publica un CVE de Tomcat 11.0.26, con el SBOM de cada imagen sé en minutos qué versiones desplegadas están afectadas, sin reconstruir ni volver a escanear nada.

## Ejercicio 7: AGENTS.md y un asistente de código

Lo desarrollé completo en [Arquitectura verificada](Arquitectura-verificada#una-regla-que-faltaba-ejercicio-7-pr-9). Resumen: un cambio que pone una consulta HTTP con `java.net.http` dentro de `Reserva` pasaba las cuatro reglas originales. `AGENTS.md` habría orientado a un asistente hacia un puerto `CatalogoSalas`, pero las instrucciones son un control **antes** del cambio que el asistente puede ignorar; el pipeline es el control **después**, y solo detecta lo que está escrito como prueba. Agregué la regla 5 a `ArquitecturaTest` y la misma restricción a `AGENTS.md` ([PR #10](https://github.com/Majo7-613/DYAS-DevSecOps/pull/10)).

## Métricas DORA

[Ejecución de `dora.yml`](https://github.com/Majo7-613/DYAS-DevSecOps/actions/runs/40606831252) (artefacto `metricas-dora`), calculada desde el historial de `cd.yml`:

```text
## Métricas DORA de Majo7-613/DYAS-DevSecOps

Despliegues revisados: 4 (exitosos: 3, fallidos: 1). Job contado: "Desplegar y verificar".

| Métrica                                    | Valor                               |
|--------------------------------------------|-------------------------------------|
| Frecuencia de despliegue                   | 3 despliegues exitosos por semana   |
| Tiempo de espera de los cambios (mediana)  | 13 min                              |
| Tasa de fallos de los cambios              | 25 %                                |
| Tiempo de restauración (mediana)           | 6 min                               |
```

### Interpretación

| Métrica | Qué la explica en este historial | Lectura |
|---|---|---|
| **Frecuencia** (3/semana) | Los despliegues de #11, del tag `v1.1.0` y de #13. Todos ocurrieron el mismo día, así que el promedio semanal subestima el ritmo real del día del taller y sobrestima el de una semana normal. | Con pocos datos, la frecuencia depende mucho de la ventana. Vale más compararla a lo largo de varias semanas. |
| **Tiempo de espera** (13 min) | Del commit a producción: unos 5–7 min de CI, 2 de publicar y 3–4 de desplegar y verificar. No incluye el tiempo que el PR esperó revisión, porque se mide desde el commit que se despliega. | Rango "élite" de DORA (menos de un día). El costo dominante es el CI, que se ejecuta dos veces: en el PR y otra vez en `main`. |
| **Tasa de fallos** (25 %) | 1 de 4: el ejercicio 5, que incumplió el SLO. | Está inflada a propósito por el ejercicio. Lo valioso es que ese fallo **se contó**: el job queda en rojo aunque la reversión haya funcionado. Si el pipeline ocultara los fallos revertidos, la métrica mentiría. |
| **Tiempo de restauración** (6 min) | Entre el despliegue fallido y el siguiente despliegue exitoso. | Bajo gracias a la reversión automática: no hizo falta que alguien notara el problema, decidiera y actuara. |

Notas sobre lo que **no** cuenta: el CD que falló por Gitleaks (merge de #4) no aparece como despliegue fallido porque nunca llegó a desplegar (el job *Desplegar y verificar* quedó *skipped*): DORA mide fallos **en producción**, y ese problema se detuvo antes. El CD cancelado de #10 tampoco cuenta.

**Para discutir (README, paso 13):**

- Si se sube el umbral de cobertura y el pipeline tarda más, empeora el **tiempo de espera de los cambios** (y, si el equipo empieza a agrupar cambios para no esperar, también la **frecuencia**).
- Si la prueba de carga detecta en el pipeline un problema que antes llegaba a producción, mejora sobre todo el **tiempo de restauración**: la reversión es automática y tarda minutos, como en el ejercicio 5. La **tasa de fallos**, tal como la calcula este script, no baja, porque cuenta el despliegue que no pasó la verificación. Pero sí baja el impacto real: el problema dura minutos en vez de quedarse hasta que alguien lo reporte. Si la prueba de carga corriera antes, en un environment `pruebas` (reto opcional 4), el problema ni siquiera llegaría a producción y entonces también bajaría la tasa de fallos.
