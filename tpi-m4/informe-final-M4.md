# Informe Final — TP Intercátedra DevOps · Módulo 4 (Ubicación y Disponibilidad)

**Fecha:** 29/11/2026  
**Equipo DevOps:** Beneyto Mateo, Cocito Maximiliano Hernan, Gonzalez Florencia, Machuanin Ezequiel, Valenzano Maximiliano.  
**Módulo evaluado:** M4 — Ubicación y Disponibilidad (implementaciones de **Grupo 03** y **Grupo 14**).

---

## 1. Resumen ejecutivo

El equipo de DevOps acompañó a los dos grupos de Desarrollo asignados al Módulo 4 (**G03** en `FRRe-DS/2026-03-TPI` y **G14** en `FRRe-DS/2026-14-TPI`) desde el diagnóstico inicial hasta la publicación en la nube, automatización de CI/CD, observabilidad y pruebas de carga.

Al 29/11/2026, **ambas implementaciones de M4 cuentan con imagen publicada en GHCR, pipeline de CI/CD con control de calidad, despliegue automático en AWS (`us-east-2`) y pruebas de carga con `k6`**. Las mediciones comparativas permitieron identificar cuellos de botella concretos de diseño e infraestructura y formular recomendaciones priorizadas por impacto.

---

## 2. Arquitectura y entornos desplegados

Cada implementación corre en una instancia EC2 separada en AWS (`us-east-2`, 2 vCPU, 2 GB de RAM), con la API expuesta por HTTP (puerto 80) y Grafana publicado en modo solo lectura por HTTPS (puerto 443, con cierre automático al finalizar el 1/12). Keycloak permanece cerrado al exterior y se accede únicamente por túnel SSH.

| Componente | Grupo 03 (`18.216.227.211`) | Grupo 14 (`3.148.168.174`) |
|---|---|---|
| **Stack de la API** | Python / FastAPI (`:8000`) | Node.js / Express (`:3000`) |
| **Base de datos y caché** | PostgreSQL 15 (`m4db`) + Redis 7 (`m4cache`) | PostgreSQL 17 (`db`) + Redis 7 |
| **Autenticación** | Keycloak 23 (`ds-2026-realm`) | Sin tokens |
| **Dependencia M3** | Simulador de M3 desde OpenAPI (`e2e/mock_m3.py`) | No consulta a M3 |
| **Frontend** | PR abierto (`devops/frontend-docker`, nginx no-root, puerto `3000`) | Mapa publicado en `/mapa.html` |
| **Imagen publicada** | `ghcr.io/frre-ds/m4-g03:latest` | Imagen pública en GHCR |
| **Grafana público** | 8 paneles (métricas, trazas y logs en AWS) | 4 paneles de salud (8 paneles en PR #15 borrador) |

---

## 3. CI/CD, seguridad y calidad

Ambos repositorios cuentan con pipelines en GitHub Actions que ejecutan en cada Pull Request y en `push` a `main`:

1. **Tests unitarios y cobertura mínima (60 %):** bloquea el pipeline si la cobertura cae por debajo del umbral.
2. **Análisis estático de seguridad (SAST con Semgrep):** valida código de aplicación y `Dockerfile` (se corrigió la ejecución como usuario no-root tanto en la API como en el `Dockerfile` del frontend de G03).
3. **Prueba de punta a punta (E2E):** levanta el stack completo con `docker compose`, ejecuta `e2e/flujo.py` contra la API real (con Keycloak y simulador de M3 en G03) y verifica el proxy del frontend en el PR de G03.
4. **Publicación de imagen y despliegue automático en AWS:** ante un `push` a `main` en verde, publica la imagen etiquetada por `sha-` y `latest` en GHCR y despliega en EC2 mediante SSH (`deploy/desplegar-aws.sh`).

**Observación de gobernanza:** ninguno de los dos repositorios tiene protección de rama activa en `main`; en G14 Desarrollo realizó 4 commits directos a `main` el 29/11 sin PR. Proteger `main` y exigir el CI en verde es una recomendación prioritaria.

---

## 4. Observabilidad (Métricas, Trazas y Logs)

Se acordaron e implementaron con OpenTelemetry las **3 métricas de negocio aprobadas por la cátedra**, junto con indicadores técnicos (pedidos/s, latencia HTTP p50/p95/p99, errores 5xx/s, CPU y memoria RSS):

- `m4_busqueda_cercanos_duracion` (p50 y p95 del tiempo de búsqueda de conductores cercanos, RF-4.2).
- `m4_ubicaciones_procesadas_total` (actualizaciones de posición procesadas, RF-4.1).
- `m4_reservas_total` con etiqueta `resultado` (`creada`, `conflicto`, `liberada`, RF-4.4).

**Estado por grupo:**
- **G03:** operativo en AWS con 8 paneles en Grafana, trazas en Tempo y logs en Loki. Se rastreó de punta a punta un conflicto HTTP 409 (`trace_id=demo-reserva-conflicto-163100` → Loki → Tempo) y una búsqueda de cercanos con 194 consultas `SCAN` a Redis. Como limitación, `httpx` y `SQLAlchemy` aún no están instrumentados, por lo que las trazas no muestran llamadas a M3 ni a PostgreSQL.
- **G14:** actualmente expone 4 paneles de sondas de salud (`/health/live` y `/health/ready`). El **PR #15** (en borrador) agrega la instrumentación completa en Express con los 8 paneles comparables con G03, pero quedó retenido antes del merge porque sobre el `main` actual la cobertura baja a 56,6 % (mínimo 60 %) y se probó con Node 20 cuando el CI usa Node 22.

---

## 5. Análisis comparativo de carga (`k6`)

Se ejecutaron cuatro escenarios de carga (**50, 100, 500 y 1000 VUs**; 30 s de subida, 1 min sostenido y 15 s de bajada) recorriendo un flujo de **5 pasos**: ubicación → estado operativo → cercanos → reserva → estimación (umbrales: < 1 % de errores y p95 < 1 s). El detalle completo de tablas y corridas figura en `hito3-analisis-carga.md`.

### Comparación resumida (AWS, 29/11)

| Escenario | G03 (FastAPI + Keycloak + M3 mock + obs.) | G14 (Express, sin tokens) |
|---|---|---|
| **50 VUs** | 20,7 ped/s · p95 8,1 s · 0 % errores | 44,0 ped/s · p95 3,5 s · 0 % errores |
| **100 VUs** | 11,4 ped/s · p95 24,7 s · 0 % errores | 42,1 ped/s · p95 9,5 s · 0 % errores |
| **500 VUs** | 100 % timeouts (28/11, sin memoria / swap) | 34,0 ped/s · p95 60 s · 8,2 % errores (solo en cercanos) |
| **1000 VUs** | 100 % timeouts (28/11) | 58,7 % errores; 1 min sin responder (se recuperó sola) |

*(Aclaración metodológica: no es una comparación 1 a 1 porque G03 valida tokens, consulta a M3 y comparte la instancia de 2 GB con su stack completo de observabilidad; sin embargo, el patrón de degradación de fondo es común a ambas implementaciones.)*

### Principales hallazgos
1. **«Cercanos» es el cuello de botella en ambas implementaciones:** sin ese paso, G03 sostiene ~200 pedidos/s en local; con él cae a ~20 pedidos/s.
2. **Trabajo secuencial por candidato:** G03 lista todas las claves de Redis (`194 SCAN`), calcula distancias en Python y hace 2 llamadas HTTP a M3 por candidato. G14 usa `GEOSEARCH` sin límite (`COUNT`) y hace 3 consultas secuenciales a Redis por candidato.
3. **Aislamiento de la lentitud:** G03 corre en un único proceso de Python (`uvicorn` sin workers, ~1 núcleo), por lo que `cercanos` arrastra a los demás endpoints (~18 s con 100 VUs). En G14 (Node.js no bloqueante), los otros 4 pasos se mantienen en ~230–340 ms hasta 500 VUs.
4. **Límite de memoria en AWS (G03):** la caída con 500 VUs se debió a agotamiento de RAM/swap en la instancia de 2 GB compartida con observabilidad (Tempo debió reiniciarse); en una máquina local de 11 GB la misma carga terminó con 0 % de errores.
5. **Degradación progresiva por datos sin expirar:** ninguna implementación elimina conductores vencidos. Al repetirse la misma carga entre el 28/11 y el 29/11, G03 cayó de 20,3 a 11,4 pedidos/s (100 VUs) y G14 de 84 a 44 pedidos/s (50 VUs).

---

## 6. Integración con M3 real y Frontend

- **Integración con M3 real (opcional):** se auditaron las imágenes publicadas de M3 (`ghcr.io/frre-ds/conductores-grupo02` y `ghcr.io/frre-ds/conductores-grupo15`) y el contrato `contratos/m3_conductores/openapi.yml`. Se resolvió mantener el simulador de M3 para la demo y las pruebas `k6` debido a tres bloqueos concretos:
  1. **Incompatibilidad de identificadores:** M4 (G03) usa `UUID` como `conductor_id`, mientras que el contrato oficial de M3 exige `int64` (enteros). Sin un acuerdo entre Desarrollo M3 y M4, M3 rechaza las consultas de M4.
  2. **Realms de Keycloak incompatibles:** G03 opera en `ds-2026-realm`, mientras que G02 configura `ds-2025-realm` y G15 utiliza su propio realm `m3`.
  3. **Capacidad de la instancia EC2:** la VM de 2 GB de G03 ya opera cerca de su límite con el stack actual.
- **Frontend:** G14 ya cuenta con `/mapa.html` publicado. Para igualar a G03, se creó la rama `devops/frontend-docker` con el Pull Request abierto (integrando `feat/frontEnd-simulador` sin modificar el código de Desarrollo, con `Dockerfile` multi-stage `nginx-unprivileged`, proxy de `/api` y `/health`, puerto `3000` y pipeline de publicación de `ghcr.io/frre-ds/m4-g03-front`), a la espera de aprobación de Desarrollo.

---

## 7. Recomendaciones priorizadas

| Prioridad | Responsable | Acción recomendada | Problema que resuelve |
|---|---|---|---|
| **1** | Desarrollo G03 | Reemplazar el recorrido completo de Redis por índice geoespacial (`GEOSEARCH`) | Cuello de botella en `cercanos` |
| **2** | Desarrollo G14 | Agregar `COUNT` a `GEOSEARCH` y usar pipeline de Redis por candidato | Latencia y timeouts en `cercanos` |
| **3** | Ambos (G03/G14) | Expirar o purgar conductores vencidos (TTL / limpieza del índice) | Degradación progresiva con el tiempo |
| **4** | DevOps | Ejecutar múltiples procesos por API (`uvicorn --workers` en G03, cluster Node en G14) | Bloqueo de otros endpoints bajo carga |
| **5** | DevOps | Ampliar RAM en AWS o separar el stack de observabilidad en otra instancia | Agotamiento de memoria / swap en G03 |
| **6** | Desarrollo G03 | Consultar a M3 en paralelo o lote con caché corto, y acordar formato de ID con M3 (`UUID` vs `int64`) | Latencia por candidato e integración M3 real |
| **7** | DevOps | Instrumentar `httpx` y `SQLAlchemy` en G03; cerrar cobertura/Node 22 y unir PR #15 en G14 | Visibilidad completa en trazas y comparación 8/8 paneles |
| **8** | DevOps + Desarrollo | Proteger `main`, exigir CI en verde y sumar una corrida corta de `k6` en el CI | Evitar despliegues sin revisión y regresiones de rendimiento |

---

## 8. Pendientes documentados al cierre del 29/11

- Subir cobertura a ≥ 60 %, alinear Node 22, agregar swap en EC2 y unir **PR #15** de G14 para activar el dashboard de 8 paneles y repetir `k6` comparativo.
- Aprobación y merge por parte de G03 del PR del frontend (`devops/frontend-docker`), publicación del paquete `ghcr.io/frre-ds/m4-g03-front` y habilitación del puerto `3000` en AWS.
- Integración con M3 real condicionada al acuerdo de contrato (`UUID` vs `int64`) y realm común entre Desarrollo M3 y M4.
- Apagado de instancias EC2 posterior a la presentación del 30/11 (cierre automático de dashboards públicos el 1/12).
