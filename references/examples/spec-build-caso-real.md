# Caso real: alta de un cobro recurrente tras firmar un contrato

Dos repos: el CRM donde se firma el contrato y el servicio de cobros. Tras la firma, el cliente recibe un enlace de un
solo uso a una página donde autoriza la domiciliación; el servicio de cobros crea la suscripción y avisa al CRM con un
mensaje firmado (HMAC). Hubo infraestructura nueva (un subdominio público para la página) y un secreto compartido. Se
completó en unas 3 h con 4 builders. Así fue cada fase, y qué cambiaría con el flujo actual.

| Fase | Lo que se hizo | Resultado | Con el flujo actual |
|---|---|---|---|
| 0 Decisiones | `AskUserQuestion` con 4 preguntas (alojamiento, importes, ámbito, caducidad del enlace), cada una con su opción recomendada | Cerradas en 1 vuelta y escritas en el doc de la fase | Igual |
| 1 Mapa | 2 Explore en paralelo, uno por repo, con 10 preguntas cada uno | Informes de hechos con fichero:línea; la spec salió de ahí | Igual |
| 2 Spec | Recorrido, invariantes I1-I6, contratos con JSON, datos y DoD por paquete | Los dos lados encajaron a la primera | Igual |
| 3 Red-team | **No se hizo** | Tres errores los cazaron los builders: una cuota «por unidad» cobrada ×1 cuando era × unidades (B1), `Referrer-Policy: no-referrer` frente al chequeo de `Origin` (A2) y un parámetro de la API de pagos renombrado en la versión instalada del SDK (A1) | Un agente sin contexto con el contrato, la spec y el SDK los habría cazado antes de construir |
| 4 Aceptación | **No hubo** | El error del importe se corrigió a mitad de construcción y obligó a reenviar mensajes a 2 builders | Un test «2 unidades → 2 × importe», aprobado por el usuario |
| 5 Preflight | Se asignaron máquinas remotas sin sondearlas: no respondían | Hubo que improvisar con la CI de GitHub en un PR en borrador | Sondear antes, o CI desde el principio |
| 6 Builders | A1 ∥ B1, luego A2 ∥ B2. A1 y A2 en un worktree aparte; B1 y B2 compartían worktree «por zonas» | B1 entregó sin correr tests: la CI sacó 2 fallos (uno de código, uno de test mal montado). Hubo cambios sin commitear cruzados | Tipo `builder` + hook `builder-check` + un worktree por builder |
| 7 Revisión | La hizo el PM (diffs, capturas) | Funcionó, pero quien revisaba era el autor de la spec | `feature-dev:code-reviewer` sin contexto |
| 8 Integración | Desplegar a test, registrar el webhook, CI real, merge de los 2 PRs y despliegue automático a producción en modo prueba (comprobado en el servidor) | Dos ejecuciones de CI canceladas por pushes de docs del PM | Agrupar los cambios de spec; no empujar con la CI corriendo |

Lo que funcionó y hay que conservar:
- La spec como fuente de verdad: cada desviación se corrigió primero allí, con commit.
- «Si choca, para y explícalo» en el brief: así salió lo de la Referrer-Policy en vez de un parche.
- Probar en un navegador real (Chromium headless) el envío del formulario, no solo con un TestClient.
- La infraestructura la hizo el PM y no un builder: verificación del dominio, DNS, mapeo del dominio, secreto y
  despliegues.
- Cerrar los agentes al acabar (`TaskStop`).
