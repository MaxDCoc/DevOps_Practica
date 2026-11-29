# Hito 3 – Análisis comparativo de carga y recomendaciones (M4)

Autor: Machuanin (integrante 4, carga y demo) · Datos del 28 y 29/11/2026

## 1. Objetivo y método

Medir cómo se comportan las dos implementaciones de M4 (G03 y G14) bajo carga, encontrar sus límites y explicar
las causas con evidencia del lado del servidor.

- **Herramienta:** k6 en Docker (`grafana/k6`). Scripts y resultados en la carpeta `k6/` de cada repo
  (G03: PR #16, unido; G14: PR #14).
- **Flujo por usuario virtual (5 pasos):** ubicación → estado operativo → cercanos → reserva → estimación, con 1 s
  de pausa entre recorridos. Cada recorrido usa un conductor nuevo.
- **Carga:** 50, 100, 500 y 1000 usuarios; 30 s de subida, 1 min sostenido y 15 s de bajada.
- **Umbrales:** menos de 1 % de errores y p95 por debajo de 1 s, en total y por paso.
- **G03:** tokens de Keycloak (`grupo-03` y `grupo-04`) pedidos una vez y compartidos; M3 reemplazado por el
  simulador del compose.
- **G14:** sin tokens; flujo basado en su `e2e/flujo.py`.
- **Del lado del servidor:** en G03, Prometheus y su dashboard de Grafana (CPU, memoria, pedidos, latencia y las 3
  métricas del módulo); en G14, las sondas de salud de su Grafana (todavía no tiene métricas de la app: PR 15).
- **Ambientes:** dos instancias de AWS (`us-east-2`) de 2 vCPU y 2 GB; G03 comparte la máquina con todo su stack de
  observabilidad. Para aislar variables, también se corrió en una compu local de 11 GB.

## 2. Resultados

### 2.1 G03 en AWS

**29/11, con desglose por paso (p95):**

| Usuarios | Pedidos/s | p95 total | Errores | Ubicación | Estado | Cercanos | Reserva | Estimación |
|---|---|---|---|---|---|---|---|---|
| 50 | 20,7 | 8,1 s | 0 % | 1,2 s | 1,3 s | 9,8 s | 860 ms | 1,2 s |
| 100 | 11,4 | 24,7 s | 0 % | 18,7 s | 18,2 s | 43,2 s | 11,4 s | 18,6 s |

Servidor: con 50 usuarios la API llegó a 1,1 núcleos; con 100, solo a 0,65, con 811 MB de swap en uso. Redis tenía
4.099 claves.

**28/11:**

| Usuarios | Pedidos/s | p95 | Errores | CPU de la API | Memoria de la API |
|---|---|---|---|---|---|
| 50 | 23,7 | 6,7 s | 0 % | hasta 1,1 núcleos | ~134 MB |
| 100 | 20,3 | 13,5 s | 0 % | hasta 1,1 núcleos | ~144 MB |
| 500 | – | 60 s (timeout) | 100 % | ~0 | cae a ~32 MB (swap) |
| 1000 | – | 60 s (timeout) | 100 % | ~0 | ~95 MB |

El p95 de la búsqueda de cercanos (`m4_busqueda_cercanos_duracion`) marca 10 s, que es el último límite del
histograma: el valor real puede ser mayor (k6 midió hasta 43 s). El 29/11 no se repitieron 500 y 1000 porque el
28/11 dejaron al servidor sin memoria.

### 2.2 G03 en una compu local (11 GB)

| Caso | Usuarios | Pedidos/s | p95 | Errores |
|---|---|---|---|---|
| Sin cercanos | 50 / 100 / 500 / 1000 | 114 / 168 / 200 / 210 | 0,1 / 0,3 / 2,7 / 6 s | 0 % |
| Con cercanos | 50 | 19 | 8,2 s | 0 % |
| Con cercanos | 500 | 15,4 | 41 s | 0 %; CPU de la API ≈1,2 núcleos todo el tiempo |

### 2.3 G14 en AWS

**29/11, con desglose por paso (p95):**

| Usuarios | Pedidos/s | p95 total | Errores | Ubicación | Estado | Cercanos | Reserva | Estimación | Sondas de salud OK |
|---|---|---|---|---|---|---|---|---|---|
| 50 | 44 | 3,5 s | 0 % | 268 ms | 233 ms | 4,6 s | 230 ms | 249 ms | 22/22 |
| 100 | 42,1 | 9,5 s | 0 % | 229 ms | 227 ms | 9,9 s | 234 ms | 222 ms | 20/20 |
| 500 | 34 | 60 s | 8,2 % | 332 ms | 320 ms | 60 s | 342 ms | 311 ms | 22/22 |
| 1000 | 86,5* | 47,3 s | 58,7 % | 7,6 s | 4,7 s | 55,5 s | falla | falla | 15/21 |

\* Sube porque la mayoría de los pedidos falla rápido: ningún «cercanos» respondió bien y casi todas las reservas y
estimaciones fallaron. Con 1000 usuarios la app dejó de responder un minuto (20:04–20:05 UTC) y se recuperó sola.
Antes de la tanda, una búsqueda de cercanos sin carga tardaba ~0,85 s.

**28/11:** 50 usuarios: 84 pedidos/s, p95 0,6 s; 100 usuarios: 74 pedidos/s, p95 4,8 s; 0 % de errores.

### 2.4 G14 en una compu local

93 / 77 / 45 / 42 pedidos/s con 50 / 100 / 500 / 1000 usuarios; con 1000, 10 % de timeouts, todos en cercanos.

## 3. Hallazgos

1. **«Cercanos» es el cuello de botella en las dos implementaciones.** Es el paso con mayor latencia en todas las
   corridas. Sin él, G03 sostiene ~200 pedidos/s en local; con él, ~20.
2. **G03 recorre todos los conductores en cada búsqueda.** Lista todas las ubicaciones de Redis (la traza de un
   pedido muestra 194 consultas `SCAN`), calcula la distancia en Python para cada una y, por cada candidato, hace
   2 consultas a M3. El costo depende del total de conductores, no de cuántos haya cerca.
3. **En G03 cercanos arrastra a todo el resto; en G14 no.** G03 corre en un solo proceso de Python (uvicorn sin
   workers, ≈1 núcleo): mientras cercanos lo ocupa, los demás pedidos esperan, y con 100 usuarios ubicación, estado
   y estimación tardan ~18 s. En G14 (Node), las consultas a Redis no bloquean, y con 100 usuarios los demás pasos
   siguen en ~230 ms (casi todo red) aunque cercanos tarde 10 s.
4. **La caída de G03 con 500 usuarios en AWS fue por memoria, no por el código.** En AWS la memoria del proceso
   cayó a ~32 MB (pasó a swap), la CPU quedó en cero y hubo que reiniciar Tempo por memoria y disco. La misma carga
   en una compu de 11 GB no dio errores (p95 de 41 s). La instancia de 2 GB comparte la RAM entre la app y todo el
   stack de observabilidad, y el 29/11 ya arrancaba con 811 MB de swap.
5. **G14 aguanta más antes de caerse, pero se cae.** Respondió siempre hasta 500 usuarios (8 % de timeouts, solo en
   cercanos); con 1000 dejó de responder del todo durante un minuto.
6. **Las dos se vuelven más lentas con el tiempo.** Ninguna limpia los conductores viejos: G03 recorre todas las
   claves de Redis y G14 deja a los vencidos en `conductores_geo`. Entre el 28 y el 29/11, con las mismas pruebas,
   G03 bajó de 20,3 a 11,4 pedidos/s con 100 usuarios, y G14 de 84 a 44 pedidos/s con 50.
7. **La observabilidad permitió descartar hipótesis.** Primero atribuimos la caída de G03 a hilos esperando a M3;
   las métricas de memoria y la prueba local mostraron que no. Límites actuales: las trazas de G03 no muestran las
   llamadas a M3 ni a PostgreSQL (httpx y SQLAlchemy no están instrumentados), los spans aparecen duplicados y G14
   todavía no tiene métricas de la app.

## 4. Comparación

| Aspecto | G03 | G14 |
|---|---|---|
| Tecnología | FastAPI (Python), PostgreSQL 15, Redis, Keycloak | Express (Node), PostgreSQL 17, Redis, sin tokens |
| Búsqueda de cercanos | Todos los conductores, distancia en Python, 2 consultas a M3 por candidato | GEOSEARCH sin límite, 3 consultas a Redis por candidato |
| Efecto en los otros pasos | Los arrastra (un proceso, ≈1 núcleo) | No los afecta hasta 500 usuarios |
| AWS, 50 usuarios (29/11) | 20,7 pedidos/s · p95 8,1 s | 44 pedidos/s · p95 3,5 s |
| AWS, 100 usuarios (29/11) | 11,4 pedidos/s · p95 24,7 s | 42,1 pedidos/s · p95 9,5 s |
| AWS, 500 usuarios | 100 % de errores (28/11, sin memoria) | 8,2 % de errores, siempre disponible |
| AWS, 1000 usuarios | 100 % de errores (28/11) | 58,7 % de errores, un minuto sin responder |
| Observabilidad | 8 paneles, trazas y logs | 4 paneles de salud (8 con el PR 15) |

No es una comparación 1 a 1: G03 valida tokens y consulta a M3 en cada búsqueda, y comparte la instancia con su
stack de observabilidad. Aun así, el patrón de fondo es el mismo en las dos: mucho trabajo secuencial por candidato
y datos que crecen sin límite.

## 5. Recomendaciones (en orden de impacto)

| # | Para | Recomendación | Hallazgo |
|---|---|---|---|
| 1 | Desarrollo G03 | Buscar con un índice geográfico de Redis (`GEOSEARCH`) en vez de listar todo y calcular en Python | 2 |
| 2 | Desarrollo G14 | `COUNT` en `GEOSEARCH` y pipeline de Redis por candidato (ya lo usan en `GET /api/v1/conductores`) | 1 |
| 3 | Ambos | Sacar a los conductores vencidos (TTL en las claves o limpieza del índice) | 6 |
| 4 | DevOps | Más de un proceso por API (workers de uvicorn en G03, cluster de Node en G14) | 3 |
| 5 | DevOps | Más memoria para G03, o la observabilidad en otra máquina | 4 |
| 6 | Desarrollo G03 | Consultar a M3 en lote o en paralelo y cachear unos segundos | 2 |
| 7 | DevOps | Instrumentar httpx y SQLAlchemy en G03; métricas de la app en G14 (PR 15) | 7 |
| 8 | DevOps | Proteger main, exigir el CI en verde y sumar una corrida corta de k6 al CI | – |

Después de cada cambio conviene repetir las mismas corridas, con datos recién cargados, y comparar contra estas
tablas.

## 6. Limitaciones

- M3 es un simulador que responde al instante: con el M3 real, las búsquedas de G03 serán más lentas.
- La red hasta `us-east-2` suma ~180–230 ms a cada pedido medido desde Argentina.
- Las corridas duran poco más de un minuto; no se probaron cargas largas.
- Los datos se acumulan entre corridas y entre días, y eso empeora los resultados (hallazgo 6): las tablas de días
  distintos no son directamente comparables.
- Las pruebas locales corrieron en la misma compu que k6.
- G14 no tiene todavía métricas de CPU y memoria de la app; del lado del servidor solo hay sondas de salud.

## 7. Evidencia

- Scripts, resúmenes de k6 (`.txt` y `.json`) y métricas del servidor por corrida: `k6/resultados/` en cada repo.
  `./k6/resumen.sh <archivos .json>` arma las tablas de este informe.
- Dashboard de G03 durante la carga del 28/11, 23:04–23:22: `k6/resultados/aws/dashboard-g03-carga.png`.
- Sondas de salud de G14 por corrida: `k6/resultados/aws-29-11/g14-sondas-salud.txt`.
- Error rastreado de punta a punta en G03: respuesta 409 `trace_id=demo-reserva-conflicto-163100` → Loki →
  Tempo `54889d5323703d24448494f33747c105`. Traza de cercanos con 194 `SCAN` (cada span figura dos veces en Tempo): `fea36110cbe5f93555fed6277f9f9f33`.
