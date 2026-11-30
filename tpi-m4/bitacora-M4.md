# Bitácora — TP Intercátedra DevOps · Módulo 4 (Ubicación y Disponibilidad)

> Actualizada al 2026-11-29 (borrador inicial del 2026-11-16).

---

## Hito 1 — Diagnóstico y acuerdos

### Mapa de módulos y repositorios

| Módulo | Descripción | Equipo de Desarrollo | Repositorio |
|---|---|---|---|
| M4 — Ubicación y Disponibilidad | Posición vigente, disponibilidad, proximidad, distancia y ETA | Grupo 03 | https://github.com/FRRe-DS/2026-03-TPI |
| M4 — Ubicación y Disponibilidad | (igual) | Grupo 14 | https://github.com/FRRe-DS/2026-14-TPI |

- Repositorio de la cátedra de Desarrollo (modelos y contratos OpenAPI): https://github.com/FRRe-DS/2026-TPI · [Contrato del M4](https://github.com/FRRe-DS/2026-TPI/blob/main/contratos/m4_ubicacion/openapi.yml)
**Módulos con los que integra M4** (según el README de G14 y el contrato):

| Módulo | Descripción | Relación con M4 |
|---|---|---|
| M3 — Conductores y Vehículos | Perfil, habilitación, vehículos, documentación y estado operativo | Informa la ubicación y el estado operativo del conductor; M4 consulta su habilitación y los cambios de disponibilidad |
| M5 — Solicitud y Despacho | Solicitudes inmediatas o activadas por reserva, candidatos, ofertas y asignación única | Consulta conductores cercanos y reserva o libera conductores durante una oferta |
| M7 — Tarifas, Pagos y Liquidaciones | Estimación, cobro, cancelación, reintegro y liquidación | Usa la distancia y el tiempo estimado para calcular tarifas |
| M9 — Reservas de Viajes | Programación futura, modificación, confirmación, recordatorio y activación | Usa la distancia y el tiempo estimado para planificar viajes diferidos |
| Servicio de mapas | Geocodificación y rutas (proveedor externo o simulado) | M4 lo usa para geocodificar direcciones y estimar distancia y tiempo |

### Integrantes

**Equipo DevOps:**

| Nombre | Usuario de GitHub |
|---|---|
| Beneyto, Mateo | `Mateodiezq0` |
| Cocito, Maximiliano Hernan | `MaxDCoc` |
| Gonzalez, Florencia | `florensg` |
| Machuanin, Ezequiel | `MachuaninEzequiel` |
| Valenzano, Maximiliano | `maxivalenzano` |

**Equipos de Desarrollo** (según el README de cada repo al 2026-11-05, a verificar):

| Grupo | Integrantes |
|---|---|
| G03 | Acevedo Gomez Amparo, Claver Gallino Samira, Echeverria Melgratti Lautaro, Gonzalez Micaela, Sanchez Abigail, Franco Quiroz Facundo Agustin, Ramirez Rocio V., Roubineau Ana Laura |
| G14 | Ahlbom Tomás, Gomez Gouiric Ana Paula, Guzman Malena Jazmín, Manzanares Medina Martina Montserrat, Rapisarda Martínez Rolón Emilia, Rodriguez Scordo Ariana Milena, Martin Rodich Victoria, Valdez Rodrigo Mariano, Suster Maximiliano, Teruel Axel Josué |

### Métricas aprobadas

Métricas propias aprobadas por la cátedra de DevOps (CPU y memoria se monitorean aparte como indicadores técnicos).

| # | Métrica | Nombre técnico (OpenTelemetry) | Qué mide | Por qué es útil |
|---|---|---|---|---|
| 1 | Tiempo de búsqueda de conductores cercanos (p50 y p95) | `m4_busqueda_cercanos_duracion` | Cuánto tarda M4 en devolver los conductores cercanos a un origen (RF-4.2) | Es la operación más pesada (consulta geoespacial) y la primera que debería degradarse con carga. M5 depende de ella para despachar |
| 2 | Ubicaciones procesadas | `m4_ubicaciones_procesadas_total` | Cuántas actualizaciones de posición recibe y guarda M4 (RF-4.1) | Es la carga de escritura constante del módulo. Si cae mientras hay conductores conectados, aparecen conductores "fantasma" (RF-4.3) |
| 3 | Reservas creadas, en conflicto o liberadas | `m4_reservas_total` (etiqueta `resultado`) | Qué parte de los intentos de reservar un conductor se crea, entra en conflicto (HTTP 409) o se libera (RF-4.4) | Mide la contención cuando varias solicitudes compiten por el mismo conductor |

### Flujo k6

Flujo de 5 pasos implementado en los scripts de `k6/` de ambos repositorios (suma el paso de estado operativo respecto de la propuesta inicial de 4 pasos).

| Punto | Definición aplicada |
|---|---|
| Recorrido (5 pasos) | 1) `PUT /api/v1/conductores/{id}/ubicacion` → 2) estado operativo del conductor → 3) `GET /api/v1/conductores/cercanos` → 4) `POST /api/v1/conductores/{id}/reserva` → 5) `GET /api/v1/rutas/estimacion` |
| Niveles de carga | 50, 100, 500 y 1000 usuarios virtuales (VUs) |
| Duración y subida progresiva | 30 s de subida, 1 min sostenido y 15 s de bajada (1 s de pausa entre recorridos) |
| Datos de prueba y umbrales | Cada recorrido usa un conductor nuevo. Umbrales: < 1 % de errores y p95 < 1 s (total y por paso) |

### Backlog

| Tarea | Hito |
|---|---|
| Abrir un issue de coordinación en cada repo | 1 |
| Incorporar OpenTelemetry en G03 | 2 |
| Incorporar OpenTelemetry en G14 | 2 |
| Elegir la plataforma de observabilidad (APM) entre las que proponga la cátedra | 2 |
| Dashboard con las 3 métricas propias e indicadores técnicos | 2 |
| Demostrar el uso de trazas (y logs) para investigar una operación o un error | 2 |
| Pipeline de CI: compilación, pruebas unitarias, E2E y análisis estático (SAST) con quality gates | 2 |
| Scripts k6 de los cuatro escenarios | 3 |
| Entorno cloud de pruebas | 3 |
| Corridas, análisis comparativo y recomendaciones | 3 |
| Informe final | 3 |

### Evidencia del Hito 1

**Acta breve** (reunión del 2026-11-05 con G03 y G14):

- Se les comunicó que DevOps va a trabajar con ellos como su equipo de DevOps.
- Pedido: repos lo más actualizados posible para el lunes 9/11.
- Estado declarado: ninguno tenía una API funcionando (G14: todo mockeado y sin tests; G03: 1 de 6 endpoints).
- Detalle en la entrada del 2026-11-05.

**Arquitectura:**

```
                +--------------------------+
  M3 / M5 ----> |  API M4                  |   G03: FastAPI (Python) :8000
                |  (una por implementación)|   G14: Express (Node.js) :3000
                +----+-------------+-------+
                     |             |
              +------v---+   +-----v------+
              | Redis    |   | Postgres   |   G03: m4db (15) / G14: db (17)
              | (cache,  |   | (datos)    |
              |  GEO)    |   +------------+
              +----------+
   G03 además: Keycloak :8080 (autenticación) y simulador de M3
```

**Issues (propuesta para cada grupo):**

*Grupo 03 — título: `[DevOps] Coordinación: CI, métricas y pruebas de carga del M4`*

> Hola! Somos el equipo de DevOps de 5.º y vamos a trabajar con ustedes en el M4: pruebas automáticas (CI), métricas de cómo anda la app y pruebas de carga. Para poder medir, necesitamos que lo que funciona esté en `main`:
>
> - [ ] Pasar `pruebas` y `feat-reserva` a `main`. En `app/main.py` de `main` no vimos `include_router` (en `pruebas` sí), así que las rutas no quedarían expuestas.
> - [ ] Cuando `main` quede andando, ponerle un tag de versión (por ejemplo `v0.1`), para saber qué versión medimos.
>
> Nosotros vamos a mandar Pull Requests con un CI mínimo (que corra los tests en cada PR) y la instrumentación de OpenTelemetry. Ustedes los revisan.

*Grupo 14 — título: `[DevOps] Coordinación: CI, métricas y pruebas de carga del M4`*

> Hola! Somos el equipo de DevOps de 5.º y vamos a trabajar con ustedes en el M4: pruebas automáticas (CI), métricas de cómo anda la app y pruebas de carga. Para poder medir, necesitamos alinear algunas cosas en `main`:
>
> - [ ] Los tests de `tests/index.test.ts` importan `../src/index.js` (la app en TypeScript de la rama `test`) y mockean `ioredis` y `pg`, así que no prueban la app en Python de `main`. ¿Los van a reescribir para que le peguen por HTTP a la app Python? ¿La rama `test` se descarta?
> - [ ] La API no tiene Dockerfile en `main` (el servicio `api` del compose está comentado). Podemos armarlo nosotros y mandarlo por PR.
> - [ ] Cuando `main` quede andando, ponerle un tag de versión (por ejemplo `v0.1`).
>
> Nosotros vamos a mandar Pull Requests con un CI mínimo y la instrumentación de OpenTelemetry. Ustedes los revisan.

**Acuerdos Desarrollo–DevOps:** se les pidió dejar los repos lo más actualizados posible para el lunes 9/11 (ver acta).

---

## Hito 2 — Instrumentación y CI

Estado: **completado en G03; parcial en G14 (CI, imagen y despliegue en verde; observabilidad de la app pendiente de resolver y unir PR #15)**.

- **Contenido mínimo:** OpenTelemetry operativo, tablero preliminar, pipeline con unitarios y E2E.
- **Evidencia registrada:**
  - **G03 (`main` `61ff5b1`):** imagen publicada (`ghcr.io/frre-ds/m4-g03:latest`), CI con 60 % de cobertura, Semgrep, E2E y carpeta `deploy/` con simulador de M3; PRs [#10](https://github.com/FRRe-DS/2026-03-TPI/pull/10), [#13](https://github.com/FRRe-DS/2026-03-TPI/pull/13), [#14](https://github.com/FRRe-DS/2026-03-TPI/pull/14) y [#15](https://github.com/FRRe-DS/2026-03-TPI/pull/15); stack de observabilidad (métricas, trazas con Tempo y logs con Loki en AWS) y [Grafana público G03](https://18.216.227.211/public-dashboards/ecf7e59d2b484d4087824f3b160411ac) con 8 paneles operativos.
  - **G14 (`main` `f77d075`):** imagen pública, CI con 60 % de cobertura, Semgrep, E2E y despliegue automático en verde; PRs [#10](https://github.com/FRRe-DS/2026-14-TPI/pull/10), [#11](https://github.com/FRRe-DS/2026-14-TPI/pull/11), [#12](https://github.com/FRRe-DS/2026-14-TPI/pull/12) y [#13](https://github.com/FRRe-DS/2026-14-TPI/pull/13). El [PR #15](https://github.com/FRRe-DS/2026-14-TPI/pull/15) (borrador con OpenTelemetry y 8 paneles comparables) **no puede unirse aún** porque sobre el `main` actual la cobertura cae a 56,6 % (mínimo 60 %) y se probó con Node 20 cuando el CI usa Node 22; mientras tanto, Grafana público de G14 muestra 4 paneles de salud.

---

## Hito 3 — Carga y cierre

Estado: **en curso (análisis comparativo redactado; cierre de pendientes y ensayo final para el 30/11)**.

- **Contenido mínimo:** cuatro escenarios de k6 en cloud, análisis comparativo, recomendaciones, informe final.
- **Evidencia registrada:**
  - Entornos cloud desplegados en AWS (`us-east-2`):
    - **G03:** API en `http://18.216.227.211/health/ready`, Grafana en `https://18.216.227.211/` ([dashboard público](https://18.216.227.211/public-dashboards/ecf7e59d2b484d4087824f3b160411ac) y [captura de respaldo](https://18.216.227.211/resultados.png)).
    - **G14:** API en `http://3.148.168.174/health/ready` (`/docs/` y `/mapa.html`), Grafana en [dashboard público](https://3.148.168.174/public-dashboards/23d9401893aa47f9bafffe230e3aea82).
  - Scripts y resultados de carga `k6`: [G03 PR #16](https://github.com/FRRe-DS/2026-03-TPI/pull/16) (unido; AWS 50 a 1000 VUs y local) y [G14 PR #14](https://github.com/FRRe-DS/2026-14-TPI/pull/14) (AWS 50 a 1000 VUs y local).
  - Análisis comparativo y recomendaciones en `hito3-analisis-carga.md`, informe final en `informe-final-M4.md` y presentación en `presentacion-m4-devops.html`.
  - Pendiente: resolver y unir PR #15 de G14 (activar observabilidad con swap en EC2), aprobación/merge del PR del frontend de G03 (`devops/frontend-docker`), completar capturas/ajustes finales de la presentación, ensayo cronometrado (10–15 min) e integración con M3 real (bloqueada por incompatibilidad de contrato `UUID` vs `int64`).

---

## Entradas de la bitácora (orden cronológico)

### 2026-11-05 — Reunión intercátedra

- **Fecha:** 2026-11-05, 16:30 a 17:30
- **Responsable/s:** Equipo DevOps
- **Módulo:** M4
- **Objetivo:** conocer a los equipos de Desarrollo asignados al M4 (G03 y G14) y acordar cómo trabajar juntos en integración continua, pruebas y observabilidad.
- **Tarea ejecutada:** reunión con los dos grupos de Desarrollo, convocada por la cátedra (Aula Magna). Se charló sobre el estado de sus repos y se les comunicó que el equipo DevOps va a trabajar con ellos como su equipo de DevOps durante el TP.
- **Decisiones/acuerdos con Desarrollo:** se les pidió dejar los repos lo más actualizados posible para el lunes 9/11, para que DevOps pueda ir tocando cada repo según lo que necesite.
- **Repositorio/issue/PR:** ninguno
- **Evidencia:** notas del equipo sobre la reunión (resumidas en Resultado).
- **Resultado:** estado declarado por cada grupo en la reunión (notas del equipo; no se verificó contra el repo ese día):
  - **G14:** se movieron a Python. Cambiaron el Dockerfile y no pueden mostrar lo que presentaron en su primera entrega. Falta lo visual y falta probar: tienen todo mockeado. No hicieron ningún test. Tienen una base de datos en Supabase que no usan. Reparto del equipo: 2 en código, 2 en base de datos, 1 en Docker, 1 en tests y 1 en Redis.
  - **G03:** usan Geopy para los mapas (en las notas figuraba "geopay"; el repo usa la librería `geopy`). No tenían nada funcionando todavía: tenían 1 de los 6 endpoints terminados. Seguían trabajando el contrato con M5 y M3. Se dividen las tareas de a dos y trabajan en ramas. No tenían tests hechos; mencionaron Playwright.
  - Para las mediciones hay que tener en cuenta el proveedor de mapas que usa cada grupo y el lenguaje.
- **Dificultad o bloqueo:** ninguno de los dos grupos tenía una API funcionando para medir. Los repos cambiaron desde entonces (ver entrada del 2026-11-16).
- **Siguiente acción:** relevamiento del módulo.

### 2026-11-16 — Relevamiento de los repos de M4

- **Fecha:** 2026-11-16
- **Responsable/s:** Equipo DevOps
- **Módulo:** M4
- **Objetivo:** identificar funcionalidades, tecnologías, repositorios, responsables y mecanismos de ejecución de cada implementación.
- **Tarea ejecutada:** lectura de commits, PRs, ramas y código de `main` y de las ramas abiertas de ambos repos, con la API pública de GitHub. **No se ejecutó ninguna de las dos aplicaciones**: los datos salen de leer el código y el historial.
- **Decisiones/acuerdos con Desarrollo:** ninguno
- **Repositorio/issue/PR:** [2026-03-TPI](https://github.com/FRRe-DS/2026-03-TPI) (PRs [#1](https://github.com/FRRe-DS/2026-03-TPI/pull/1) y [#2](https://github.com/FRRe-DS/2026-03-TPI/pull/2)) · [2026-14-TPI](https://github.com/FRRe-DS/2026-14-TPI)
- **Evidencia:** commits y archivos enlazados en la tabla.
- **Resultado:**

| | Grupo 03 | Grupo 14 |
|---|---|---|
| **Funcionalidades** (endpoints del contrato en `main`) | Ubicación y geocodificación implementados. Cercanos implementado como `POST` (el contrato dice `GET`). Reserva y estimación son esqueletos (la ruta de estimación es `/estimacionruta`, el contrato dice `/rutas/estimacion`). `estado-operativo` no existe. `/health/live` está; `/health/ready` tiene la ruta mal escrita (`"ready"` sin barra) | 2 endpoints fuera del contrato: `POST /api/v1/ubicaciones` y `GET /api/v1/conductores/cercanos` (sin filtro por tipo de vehículo). En un fallo devuelve HTTP 200 con `{"error": …, "status": 500}`. En la rama `test`: los 6 endpoints del contrato más `/health/live` y `/health/ready` |
| **Tecnologías** | Python/FastAPI, Postgres 15, Redis 7, Keycloak 23 | `main`: Python/FastAPI + asyncpg + Redis. Según el equipo, la app es Python y los tests se escriben en TypeScript. Rama `test`: TypeScript/Express 5 + ioredis + pg |
| **Repositorios** (`main` al 2026-11-16 y ramas abiertas) | `main`: [`584de9d`](https://github.com/FRRe-DS/2026-03-TPI/commit/584de9d) (14/11). Ramas sin mergear: [`pruebas`](https://github.com/FRRe-DS/2026-03-TPI/tree/pruebas) (+3 commits, 9/11), [`feat-reserva`](https://github.com/FRRe-DS/2026-03-TPI/tree/feat-reserva) (+17, hasta el 15/11), [`feat-estimacion`](https://github.com/FRRe-DS/2026-03-TPI/tree/feat-estimacion) (+6, 8/11), `feat-estado-operativo` (solo el contrato, 6/11) | `main`: [`d0ce028`](https://github.com/FRRe-DS/2026-14-TPI/commit/d0ce028) (9/11). Rama sin mergear: [`test`](https://github.com/FRRe-DS/2026-14-TPI/tree/test) ([`src/index.ts`](https://github.com/FRRe-DS/2026-14-TPI/blob/test/src/index.ts)), 1 commit del 5/11, 4 commits detrás de `main` |
| **Responsables** (según commits) | `facundo0174` (contrato, Keycloak, cercanos), `rocio-ramirez2020` (reserva, imports Docker), `lauroub` (tests), `Law2512` (RF-4.1) | `teruelaxel` (tests), `msuster034` (versión TypeScript), `arianascordo` (Redis, contrato), `viccmartin` (base de datos), `ElRespetador` (endpoints en Python) |
| **Mecanismos de ejecución** | Compose con Keycloak, `m4db`, `m4cache` (Redis) y `api`, con `--reload` activo en `main`. Archivo `.env` subido al repo. Tests: 1 archivo en `main`; la rama `pruebas` agrega 7 unitarios y 3 de integración (pytest). CI: 0 workflows. OpenTelemetry: solo `opentelemetry-api`, sin SDK ni exporter | Compose con `db` y `redis`; el servicio de la API está comentado en `main`. La rama `test` agrega un servicio `backend` con Node 20 y sube `node_modules` y `dist` (2.414 archivos). Tests: pruebas SQL de la base y `tests/index.test.ts` (vitest y supertest, con mocks) que importa `../src/index.js`, la app TypeScript que no está en `main`. CI: 0 workflows. OpenTelemetry: solo `opentelemetry-api` en `requirements.txt` |

- **Dificultad o bloqueo:**
  - G03: en `app/main.py` de `main` no se encontró `include_router`, y las ramas `pruebas` y `feat-reserva` corrigen imports para Docker. Hoy no hay endpoints medibles en `main` ([archivo](https://github.com/FRRe-DS/2026-03-TPI/blob/584de9d/app/main.py)).
  - G14: la app es Python (`main`) y, según el equipo, los tests se escriben en TypeScript. Pero los tests subidos a `main` el 8 y 9/11 ([`tests/index.test.ts`](https://github.com/FRRe-DS/2026-14-TPI/blob/main/tests/index.test.ts)) importan `../src/index.js` y llaman `request(app)`: prueban la app Express de TypeScript, que solo existe en la rama `test`, y no la de Python. Hay que alinearlos con la app de `main` antes de usarlos en el CI.
- **Siguiente acción:** pedir a cada grupo las definiciones pendientes.

### 2026-11-26 — Pruebas locales de G03 y correcciones de endpoints

- **Fecha:** 2026-11-26
- **Responsable/s:** Equipo DevOps
- **Módulo:** M4 (G03)
- **Objetivo:** levantar la aplicación de G03 en entorno local con Docker Compose y validar sus endpoints principales antes de instrumentar y medir.
- **Tarea ejecutada:** levantamiento de G03 con `compose.ambiente.yml`, corrección de fallos en ubicación, estado operativo y búsqueda de conductores cercanos, y medición preliminar de latencia de `cercanos`.
- **Decisiones/acuerdos con Desarrollo:** G03 revisó y aprobó el PR con las correcciones.
- **Repositorio/issue/PR:** [2026-03-TPI PR #10](https://github.com/FRRe-DS/2026-03-TPI/pull/10) (unido)
- **Evidencia:** PR #10 mergeado en `main` y compose de ambiente probado localmente.
- **Resultado:** G03 funcionando de punta a punta con la versión del 26/11. Medición base de `cercanos`: 87 ms con 50 conductores y 1,1 s con 1000 conductores.
- **Dificultad o bloqueo:** en el primer arranque del compose original de G03 la API fallaba si la base de datos no estaba lista; estado operativo compartía el límite de pedidos de `cercanos`.
- **Siguiente acción:** preparar CI/CD, publicación de imagen, observabilidad y plan de reparto final.

### 2026-11-27 — Replanificación v2 y detección de dependencia con M3 en G03

- **Fecha:** 2026-11-27 (noche)
- **Responsable/s:** Equipo DevOps
- **Módulo:** M4 (G03)
- **Objetivo:** repartir tareas concretas por integrante de cara a la presentación del 30/11 y alinear nombres de imágenes, puertos, variables y métricas aprobadas.
- **Tarea ejecutada:** elaboración del plan versión 2 (`plan-equipo-M4-v2.pdf`) con reparto de responsabilidades entre los 5 integrantes y revisión del último cambio unido a `main` por G03.
- **Decisiones/acuerdos con Desarrollo:** se mantienen PRs chicos en ramas propias sin unir en repos de Desarrollo sin su aprobación.
- **Repositorio/issue/PR:** [2026-03-TPI](https://github.com/FRRe-DS/2026-03-TPI)
- **Evidencia:** documento `plan-equipo-M4-v2.pdf` con acuerdos técnicos (`ghcr.io/frre-ds/m4-g03`, etiqueta `m4-g03`, métricas aprobadas, `OTEL_EXPORTER_OTLP_ENDPOINT`, `M3_BASE_URL`, `M3_SERVICE_TOKEN`).
- **Resultado:** reparto acordado (1: Imágenes/CI, 2: Observabilidad, 3: Nube/publicación, 4: Carga/demo, 5: Integración/frontend/bitácora).
- **Dificultad o bloqueo:** G03 unió a `main` un cambio por el cual `conductores cercanos` consulta al módulo M3 (Conductores); sin M3 configurado, el endpoint devolvía HTTP 500. Cuenta de AWS inicialmente con problemas de acceso.
- **Siguiente acción:** incluir un simulador/mock de M3 en `deploy/`, publicar imagen con CI y destrabar acceso a AWS.

### 2026-11-28 — Publicación de imágenes, CI/CD, despliegue en AWS, Grafana y carga k6 (G03 y G14)

- **Fecha:** 2026-11-28
- **Responsable/s:** Maximiliano Hernan Cocito (Int. 1), Mateo Beneyto (Int. 2), Maximiliano Valenzano (Int. 3), Ezequiel Machuanin (Int. 4)
- **Módulo:** M4 (G03 y G14)
- **Objetivo:** publicar imágenes y pipelines de CI de G03 y G14, desplegar ambas instancias en AWS con Grafana público y ejecutar pruebas de carga `k6`.
- **Tarea ejecutada:**
  - **Cocito:** publicación y prueba de `ghcr.io/frre-ds/m4-g03:latest` con CI en verde; carpeta `deploy/` en `main` levanta todo con un simulador de M3 incluido (cubre la necesidad urgente del mock de M3). Actualización de G14 al mismo nivel que G03 en imagen y CI; se reincorpora G14 al alcance del equipo (observabilidad, despliegue en AWS, k6 y bitácora).
  - **Valenzano:** acceso a AWS habilitado; despliegue de G03 en EC2 (`http://18.216.227.211/health/ready` respondiendo `200 OK`) y apertura de PR #14 para automatizar el deploy a AWS; despliegue de G14 en una segunda instancia EC2 (`http://3.148.168.174/health/ready`, `http://3.148.168.174/docs/`) y apertura de PR #13; publicación de Grafana por HTTPS (puerto 443) en modo solo lectura sin login para G03 y G14, con cierre automático de acceso público al finalizar el 1/12.
  - **Beneyto:** stack de observabilidad de G03 finalizado (métricas, trazas y logs listos para Grafana).
  - **Machuanin:** ejecución de pruebas de carga `k6` contra G03 en AWS (escalando hasta 500 y 1000 VUs).
- **Decisiones/acuerdos con Desarrollo:** despliegue en dos instancias EC2 separadas (una por grupo). PRs abiertos para automatización de deploy en ambos repos.
- **Repositorio/issue/PR:** [2026-03-TPI PR #13](https://github.com/FRRe-DS/2026-03-TPI/pull/13), [PR #14](https://github.com/FRRe-DS/2026-03-TPI/pull/14) y [PR #15](https://github.com/FRRe-DS/2026-03-TPI/pull/15) · [2026-14-TPI PR #10](https://github.com/FRRe-DS/2026-14-TPI/pull/10), [PR #11](https://github.com/FRRe-DS/2026-14-TPI/pull/11), [PR #12](https://github.com/FRRe-DS/2026-14-TPI/pull/12) y [PR #13](https://github.com/FRRe-DS/2026-14-TPI/pull/13)
- **Evidencia:**
  - G03 API: `http://18.216.227.211/health/ready` (`200 OK`, `{"status":"READY"}`).
  - G03 Grafana: [dashboard público](https://18.216.227.211/public-dashboards/ecf7e59d2b484d4087824f3b160411ac) (8 paneles con datos de carga) y [captura de respaldo](https://18.216.227.211/resultados.png).
  - G14 API: `http://3.148.168.174/health/ready` y `/docs/`.
  - G14 Grafana (sondas iniciales): [dashboard público](https://3.148.168.174/public-dashboards/23d9401893aa47f9bafffe230e3aea82).
- **Resultado:** ambos grupos corriendo en AWS con imágenes publicadas y CI; G03 con observabilidad completa y pruebas de carga `k6` verificadas en Grafana.
- **Dificultad o bloqueo:**
  - Durante la prueba de carga de G03 hubo que reiniciar Tempo por presión de memoria y disco (se recuperó respondiendo `200 OK` sin perder archivos versionados).
  - El dashboard inicial de G14 solo medía disponibilidad y latencia de `/health/live` y `/health/ready`, sin métricas de negocio comparables con G03.
- **Siguiente acción:** instrumentar la API de G14 con OpenTelemetry para igualar los 8 paneles de G03 y avanzar con la presentación.

### 2026-11-29 — Instrumentación de G14 (PR #15), PRs de k6, auditoría de estado y presentación

- **Fecha:** 2026-11-29
- **Responsable/s:** Maximiliano Hernan Cocito (Int. 1), Ezequiel Machuanin (Int. 4), Maximiliano Valenzano (Int. 3), Florencia Gonzalez (Int. 5)
- **Módulo:** M4 (G03 y G14)
- **Objetivo:** equiparar la observabilidad de G14 con la de G03, completar el análisis comparativo de carga, verificar el estado real de ambos repositorios y ajustar la presentación y la bitácora.
- **Tarea ejecutada:**
  - **Machuanin:** validación del dashboard de G14, apertura de PRs de `k6` en ambos repositorios (`G03 #16` y `G14 #14`), redacción del análisis comparativo (`hito3-analisis-carga.md`) y armado de la presentación (`presentacion-m4-devops.html`).
  - **Valenzano:** instrumentación de la API de G14 (Express/Node.js) con OpenTelemetry, Collector, Prometheus, Loki y Tempo, y creación de los 8 paneles comparables con G03. Apertura de PR #15 en borrador con CI inicial en verde (incluyendo E2E con correlación entre Loki y Tempo).
  - **Cocito:** auditoría integral del estado de G03 (`main` `61ff5b1`) y G14 (`main` `f77d075`) plasmada en `estado-M4-29-11.pdf`, identificando alertas de cobertura en PR #15, cambios directos a `main` de G14 y correcciones necesarias en la presentación.
  - **Gonzalez:** actualización de la bitácora (flujo `k6` de 5 pasos, arquitectura Express + Postgres 17, PRs de ambos repos y estado real de Hitos 2 y 3); contenerización del frontend de G03 (`devops/frontend-docker`: merge limpio de `feat/frontEnd-simulador`, `Dockerfile` multi-stage con `nginx-unprivileged`, proxy `/api` y `/health`, puerto 3002, integración en `compose.ambiente.yml`, `desplegar-aws.sh` y `ci-cd.yml`); relevamiento técnico de integración con M3 real (`conductores-grupo02` y `conductores-grupo15`); actualización de diapositiva 12 y redacción del informe final (`informe-final-M4.md`).
- **Decisiones/acuerdos con Desarrollo:**
  - Se documentó en PR #15 para validación de G14 una diferencia funcional respecto a G03: G14 elimina la reserva al liberarla (una segunda liberación sin reserva activa no entra en el contador), mientras que G03 conserva el estado liberado y la registra como idempotente.
  - Desarrollo de G14 subió 4 cambios directos a `main` sin PR (cada uno desplegado automáticamente), agregando `/mapa.html`, una copia del archivo en la raíz y el endpoint `GET /api/v1/conductores`. En G03 avanzó la rama `feat/frontEnd-simulador` sin conflictos (aún sin `Dockerfile` ni tests), mientras que la rama de RabbitMQ presenta conflictos.
- **Repositorio/issue/PR:** [2026-03-TPI PR #16](https://github.com/FRRe-DS/2026-03-TPI/pull/16) (k6) · [2026-14-TPI PR #14](https://github.com/FRRe-DS/2026-14-TPI/pull/14) (k6) y [PR #15](https://github.com/FRRe-DS/2026-14-TPI/pull/15) (observabilidad, borrador) · [CI run #46224287859](https://github.com/FRRe-DS/2026-14-TPI/actions/runs/46224287859)
- **Evidencia:** `estado-M4-29-11.pdf`, `hito3-analisis-carga.md`, `presentacion-m4-devops.html`, PRs de `k6` y PR #15 de G14.
- **Resultado:** análisis comparativo y presentación avanzados; ambos servicios operando en AWS (`READY`). Identificados los ajustes concretos para igualar G03 y G14 antes del lunes 30/11.
- **Dificultad o bloqueo:**
  - **Alerta en PR #15 de G14:** unido al `main` actual de G14, la cobertura baja a 56,6 % (el mínimo del CI es 60 %), por lo que el pipeline fallaría y no desplegaría; además se probó con Node 20 cuando el pipeline usa Node 22. No debe unirse hasta sumar tests y alinear la versión de Node.
  - **Integración con M3 real (opcional):** al revisar el contrato oficial (`contratos/m3_conductores/openapi.yml`) y las imágenes publicadas (`ghcr.io/frre-ds/conductores-grupo02` y `conductores-grupo15`), se detectaron tres bloqueos: (1) incompatibilidad de identificadores (M4 usa `UUID` y M3 exige `int64`), (2) realms de Keycloak distintos (`ds-2026-realm` en G03 vs `ds-2025-realm` en G02 y `m3` en G15), y (3) límite de 2 GB de RAM en la instancia EC2 de G03. Por esto se mantiene el simulador de M3 para la demo y `k6`.
  - **Frontend de G03:** la rama `devops/frontend-docker` ya está subida con PR listo, pendiente de aprobación/merge de Desarrollo y posterior habilitación del puerto 3002 y visibilidad pública del paquete `ghcr.io/frre-ds/m4-g03-front`.
- **Siguiente acción:** subir cobertura y unir PR #15 en G14 (con swap en EC2), aprobar/unir el PR del frontend de G03, completar capturas de la presentación y realizar el ensayo conjunto para el lunes 30/11.
