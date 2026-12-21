---
name: orchestrating-agent-teams
description: >
  Orquesta varios agentes de Claude Code: subagentes, teammates con nombre, builders y Workflow. Su núcleo es el
  flujo spec → build con gates: decisiones, mapa de solo lectura, spec, red-team de la spec, tests de aceptación,
  builders con DoD comprobado por hook, revisión independiente e integración. Úsala cuando haya que lanzar,
  coordinar o depurar varios agentes; cuando una tarea multi-fichero o multi-repo vaya a pasar por una spec antes de
  construir; o al decidir entre un solo agente, subagentes, un equipo o un Workflow. Triggers: «equipo de agentes»,
  «subagentes», «multi-agente», «en paralelo», «divide el trabajo», «enjambre», «spec», «SDD», «hazme de PM»,
  «project manager», «levanta agentes», «revisión multi-perspectiva», «team», «swarm», «parallel agents». También
  ante teammates atascados, ficheros pisados o agentes que dicen «hecho» sin estarlo.
---

# Orquestar agentes

Lo caro de varios agentes no son los tokens. Es que cada traspaso pierde detalle y que un agente cuenta su trabajo
mejor de lo que está. Esta skill pone los controles donde el agente no se los puede saltar: en la spec, en los tests,
en un hook y en un revisor que no ha visto la conversación. El brief es la capa más blanda.

## 1. Antes de lanzar nada: ¿hace falta?

| Situación | Herramienta | Coste aprox. |
|---|---|---|
| Lo resuelve un agente en < 10 min, o son unas pocas llamadas que ya sabes hacer | Tú mismo | 1× |
| Piezas independientes que solo reportan (buscar, mapear, revisar) | `Agent` (Explore / general-purpose), en paralelo en un mensaje | 1,5-2× |
| Construir desde una spec, por paquetes con DoD | `Agent(subagent_type: "builder")`: **§3, flujo spec → build** | 2-4× |
| Los agentes tienen que hablar entre sí (hipótesis rivales, revisión cruzada) | Teammates con `name` + `SendMessage` | 3-10× |
| Decenas de agentes o una orquestación repetible y determinista | `Workflow` (**solo con opt-in explícito**: «ultracode», «usa un workflow», o skill que lo pida) | según script |

Si la respuesta es «tú mismo» o «subagentes», dilo y no montes equipo. Detalle en `references/decision-framework.md`.

## 1 bis. El PM y su contexto (contra el context rot)

La sesión con el usuario es el PM: decide, reparte, verifica e integra. Su contexto es lo más caro de la tarea, porque
dura toda la tarea; el de un subagente se tira al acabar.
- **Agentes efímeros**: un `Agent` nuevo por paquete o por pregunta, y `TaskStop` al entregar. `SendMessage` solo
  para corregir el mismo paquete; nunca para encadenarle otro trabajo a un agente con el contexto ya cargado.
- **El PM no lee volcados.** Leer código, logs o docs largos lo hace un Explore que devuelve hechos con fichero:línea.
  Tú lees diffs, líneas de resumen de tests y capturas.
- **El estado vive en ficheros, no en la conversación**: la spec y un tablero en el relevo del repo (paquete, agente,
  rama, SHA, estado del check, decisiones). Al compactar se pierde lo dicho en el chat, no lo commiteado.
- **Lo que no puede romperse va en un control, no en una frase**: un «no hagas push a main» en el chat se olvida al
  compactar; un hook, una deny rule o la CI, no.
- **Presupuesto de contexto del PM: ~40 %.** Mira `/context` (o el aviso de contexto) al cerrar cada fase. Si
  pasas de ~40 %, antes de seguir vuelca el estado al tablero, commitea y compacta (o abre sesión nueva, que arranca
  leyendo el tablero, la spec y los briefs). Por encima, el PM coordina peor justo en la integración, que es lo más
  delicado.
- **Briefs como fichero, uno por paquete**: `docs/paquetes/<paquete>.md` (por ejemplo `docs/paquetes/A1.md`),
  commiteado en la rama base antes de lanzar al builder. El prompt del `Agent` solo dice «lee
  `docs/paquetes/A1.md` y cúmplelo». Así el brief sobrevive a la compactación, el usuario puede revisarlo y un
  builder relanzado lee exactamente lo mismo. Los briefs apuntan a ficheros (spec §, fichero:línea) en vez de pegar
  su contenido.

## 2. Las herramientas que existen hoy

Comprueba siempre la descripción viva del Agent tool en tu sesión: manda sobre esta tabla (verificado el 20-dic-2026).

- **`Agent`**:
  - `subagent_type`: `Explore` (solo lectura, localiza), `Plan`, `general-purpose`, `builder` (§3), `fork` (hereda
    tu contexto y corre en segundo plano), `claude-code-guide` y los agentes de plugins.
  - `name`: lo hace direccionable por `SendMessage`.
  - `model` (`sonnet`, `opus`, `haiku`, `fable`): usa `fable` solo donde aporte criterio.
  - `effort`: solo si alguien lo pide.
  - `isolation`: `"worktree"` da una copia aislada del repo de la sesión; `"remote"`, si está disponible.
  - Los subagentes corren en segundo plano y avisan al acabar; no hay que hacer polling.
- **Lo que ya NO hay que usar**:
  - `team_name` y `mode` del Agent tool: están deprecados y se ignoran.
  - `TeamCreate` / `TeamDelete`, `plan_approval_response` y `shutdown_request` como mensaje: no existen en este harness.
  - La sesión tiene un único equipo implícito; los agentes con nombre entran en él solos.
- **`SendMessage(to: name)`**: continúa un agente con su contexto intacto. Un `Agent` nuevo empieza de cero.
- **`TaskStop(task_id: name)`**: para un teammate o un agente con nombre. Ciérralos en cuanto acaben; si no, quedan
  vivos (`ListAgents` los lista).
- **Hooks**:
  - Un subagente entrega con la herramienta `SubagentHandback`, y esa llamada termina su ejecución. El control que
    vale es un `PreToolUse` sobre `SubagentHandback`: si deniega (`permissionDecision: "deny"`), el agente sigue
    trabajando. Un `SubagentStop` que bloquea después ya no lo hace seguir (prueba real del 21-dic-2026).
  - `SubagentStop` tiene matcher por tipo de agente y bloquea por JSON `{"decision":"block","reason":…}`; aquí solo sirve de respaldo.
  - `TaskCompleted` y `TeammateIdle` existen si están activos los agent teams experimentales
    (`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`).
- **Agentes custom** en `~/.claude/agents/*.md`: se leen al **arrancar la sesión**; uno recién creado no está
  disponible hasta la siguiente.

## 3. Flujo spec → build

Para tareas multi-fichero, multi-repo o que tocan producción. Cada fase tiene un **gate**: no se pasa a la siguiente
sin cumplirlo. Tú eres el PM: decides, verificas e integras. No implementas los paquetes.

| # | Fase | Quién | Gate de salida |
|---|---|---|---|
| 0 | **Decisiones** | Tú + usuario | Lo que es del usuario, cerrado con `AskUserQuestion` (opción recomendada primero) y escrito en el relevo del repo |
| 1 | **Mapa** | 1 `Explore` por repo, en paralelo | Informes de hechos con fichero:línea, sin diseño. Tú no lees volcados |
| 2 | **Spec** | Tú | Fichero en el repo, commiteado (plantilla en `references/prompt-templates.md` § Spec): recorrido, invariantes, contratos con ejemplos JSON, datos, DoD por paquete y fuera de alcance |
| 3 | **Red-team de la spec** | 1 agente que **no ha visto la conversación** | Hallazgos con cita literal, resueltos en la spec (con commit) antes del primer builder |
| 4 | **Tests de aceptación** | 1 `general-purpose` desde los invariantes (no un builder: a esos se les prohíbe tocarlos); aprueba el usuario | En `tests/acceptance/` (o el equivalente del repo), commiteados y en rojo. Uno por invariante y uno por cada cifra o regla de negocio (importes, cuotas, plazos) |
| 5 | **Preflight** | Tú | Lo de abajo, comprobado de verdad, y los briefs `docs/paquetes/*.md` commiteados |

**Velocidad.** El tiempo se va en lo que piensan los agentes y en encadenar fases, no en cálculo (caso real, 21-dic-2026:
mapa 1 min, red-team 6 min, tests de aceptación 9 min, check en una máquina remota 30 s). Para acortarlo:
- Las fases 3 y 4 van **en paralelo**, lanzadas en el mismo mensaje, y el preflight (fase 5) mientras corren. Si el
  red-team cambia la spec, el de los tests ajusta solo lo afectado.
- `model: "sonnet"` en lo mecánico (mapa, tests de aceptación, verificador de hallazgos); el modelo de la sesión, o
  Opus, donde hace falta criterio (red-team, builders, revisor).
- Integra y lanza la fase siguiente en cuanto llega cada informe; no esperes a tener todos.
- Las máquinas remotas descargan el portátil y aceleran suites pesadas, pero no acortan el pensar de los agentes.
| 6 | **Builders** | `subagent_type: "builder"`, un paquete cada uno | El hook `builder-check` acepta la entrega (`SubagentHandback`): árbol limpio, rama propia con commits, push y el `check.sh` de la base en verde |
| 7 | **Revisión independiente** | `feature-dev:code-reviewer` o agente fresco, con el diff y la spec, sin tu conclusión | Hallazgos verificados y resueltos. No revisa quien escribió la spec |
| 8 | **Integración** | Tú | CI real en verde (leyendo la línea de resumen), merge según las reglas del repo, agentes cerrados, spec y relevo al día |

**Fase 3: red-team de la spec.** Le das la spec, el contrato o la fuente de negocio y la ruta del SDK instalado. Comprueba:
- que cada número o regla de cobro apunte a su cláusula o fuente;
- que el texto y los ejemplos digan lo mismo (máscaras, JSON, formatos);
- que cada nombre de API exista en los tipos instalados (grep en `.venv`/`site-packages` o `node_modules`);
- las cabeceras y políticas transversales (CSP, Referrer-Policy, CORS, cookies, auth) cruzadas con cada flujo del recorrido.

Plantilla en `references/prompt-templates.md` § Red-team.

**Fase 5: preflight.**
- `.claude/base` (una línea: la ref de la rama base, p. ej. `origin/feat/integracion`) y `.claude/check.sh` commiteados y
  subidos en la rama base. El check corre los tests del paquete más los de aceptación, y falla si
  `tests/acceptance/` ha cambiado. El hook corre el `check.sh` **de la base**, no el de la rama del builder, y
  bloquea si el builder toca esos dos ficheros (plantilla en `references/check-sh.md`). Sin check, el hook solo avisa.
- Un worktree y una rama por builder, con `isolation: "worktree"` explícito. El worktree sale del repo de la
  sesión (tu `cwd`), y desde él el agente **no puede** usar git en otra carpeta: el harness lo bloquea (visto el
  21-dic-2026). Así que el brief empieza con `git checkout -B <rama> origin/<base>` dentro de su worktree, no con
  «trabaja en <ruta>». Nunca «zonas de ficheros» dentro de un mismo worktree.
- Los recursos asignados, sondeados de verdad: la máquina o el runner remoto, la cuota de CI, las credenciales de test. Si el runner
  no responde, la CI del repo (PR en borrador) desde el principio.
- Si hay máquinas remotas, la parte pesada del `check.sh` (suite, build, Docker) corre allí y los builders siguen en
  local: el portátil no se carga y el hook, los permisos y los avisos de fin siguen igual (`references/check-sh.md`
  § Tests pesados en máquinas remotas). Esto no descarga la memoria del PM; eso lo hacen los agentes efímeros.
- Los secretos y la infraestructura que sean del usuario, pedidos ya, en paralelo, no al final.

**Fase 6: builders.**
- **Como mucho 3 builders a la vez**, y nunca dos sobre los mismos ficheros. Lo dependiente va en secuencia: el
  siguiente arranca cuando el anterior está integrado.
- Brief en `docs/paquetes/<paquete>.md`, con la plantilla (`references/prompt-templates.md` § Builder): hechos
  fichero:línea, decisiones que no se reabren, alcance, comando de tests y formato del informe, con `REPO:` en la
  última línea. Commiteado y subido en la base; los builders no lo editan (el hook protege `docs/paquetes/`).
- El DoD no va en el brief como «corre los tests»: lo hace cumplir el hook.
- Cuando un builder se desvía con razón, corrige la spec primero (commit) y avisa a los demás afectados.
- Un informe sin la salida real del check se devuelve, aunque diga «hecho».

**Fase 7: revisión.** Tres trabajos separados: un agente fresco **encuentra** (con fichero:línea), otro **verifica**
cada hallazgo contra el código, y el builder del paquete (o uno nuevo con su brief) **arregla** los que se sostienen.
Una ronda basta; estilo como «menor» y como mucho 5, o las rondas no acaban.

**Fase 8: integración.**
- Corre tú el check una vez más antes del merge: el hook deja pasar tras 3 bloqueos.
- No empujes cambios de docs a un PR con la CI corriendo: la cancelan por concurrencia, aunque el workflow tenga
  `paths-ignore`, porque en un PR los paths se miden sobre todo el diff. Agrúpalos.
- Merge propio solo donde esté autorizado (memoria del proyecto o reglas de rama). Si no, PR y se lo dejas al usuario.

## 4. Equipos de perspectiva (cuando sí hablan entre sí)

Throughput (dividir) y perspectiva (multiplicar miradas) son cosas distintas. En perspectiva, todos miran lo mismo
con lentes distintas (seguridad / rendimiento / tests; hipótesis rivales) y se desafían por `SendMessage`. Pídeles
explícitamente que manden evidencia a quien la contradiga. Sin eso, cada uno trabaja aislado y el equipo no aporta
nada. Plantillas en `references/prompt-templates.md`.

## 5. Esperas e idle

- Un agente en idle está esperando, no atascado. Los mensajes llegan solos: no hagas polling.
- **Si un agente espera un job (CI, runner remoto, render), arma tú tu propia espera sobre el job** (`gh run watch` en segundo
  plano, fichero de salida) y lee la salida real. El aviso del agente puede perderse, y un wrapper que sale con 0 no
  significa que haya pasado (caso real: 17 h en idle con el job ya acabado).
- Lo que entrega un agente es una afirmación. Lee el diff, mira las capturas y corre el check.

## 6. Anti-patrones (con el caso real que los enseñó)

1. **Spec sin red-team.** En un caso real (alta de un cobro recurrente tras firmar un contrato) la spec traía tres errores y los cazaron
   los builders por suerte:
   - una cuota «por unidad» cobrada una sola vez cuando el contrato dice × unidades;
   - `Referrer-Policy: no-referrer` junto a un chequeo de Origin: el POST sale con `Origin: null` y nadie podría autorizar;
   - un parámetro de la API del proveedor de pagos, renombrado en la versión instalada del SDK.
   → Fase 3.
2. **«Corre los tests» solo en el brief.** Un builder entregó sin correrlos y la CI sacó 2 fallos. → hook `builder-check`.
3. **Worktree compartido por zonas.** Los cambios sin commitear de un agente confundieron a otro. → un worktree por builder.
4. **Recursos sin sondear.** Se asignaron tests a unas máquinas remotas que no respondían. → preflight.
5. **El PM revisa su propia spec.** → revisor independiente (fase 7).
6. **Briefs vagos.** Sin alcance, contexto con fichero:línea, salida, DoD y «para y explícalo si choca». → plantilla.
7. **`git stash` sin etiqueta.** El stash se comparte entre worktrees y sesiones. → commit WIP.
8. **Agentes sin cerrar.** Quedan vivos y gastan. → `TaskStop` al acabar.
9. **Más de 3 builders a la vez** (o más de 4-5 agentes de lectura) sin Workflow: la coordinación cuesta más de lo
   que aporta.
10. **El PM leyendo de todo.** Su contexto se pudre y la calidad de las decisiones cae al final de la tarea. → §1 bis.

## Referencias

- `references/decision-framework.md`: árbol de decisión y costes.
- `references/prompt-templates.md`: spec, red-team, tests de aceptación, builder, revisor, mapa y perspectiva.
- `references/check-sh.md`: plantilla de `.claude/check.sh` y cómo funciona el hook `builder-check`.
- `references/troubleshooting.md`: fallos y su arreglo.
- `references/examples/spec-build-caso-real.md`: un caso completo, con lo que fue bien y lo que no.
