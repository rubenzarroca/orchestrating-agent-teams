# Fallos y arreglos

| Síntoma | Causa | Arreglo |
|---|---|---|
| `Agent type 'builder' not found` | Los agentes de `~/.claude/agents/` se leen al arrancar la sesión | Sesión nueva. Mientras tanto, `general-purpose` con el brief de builder y `check.sh` corrido por ti |
| El builder dice «hecho» y la CI falla | El DoD estaba solo en el brief | Usa `subagent_type: builder` (hook) y un `check.sh` que corra los tests de verdad |
| El hook no bloquea | Agente sin tipo `builder`, informe sin `REPO:`, o un bloqueo por exit 2 que `run-py.sh` convirtió en 1 | Tipo `builder`; línea `REPO:`; bloquear por JSON. Mira `~/.claude/hooks/builder-check/estado/<agent_id>.json` |
| Cambios sin commitear de otro agente en tu worktree | Worktree compartido «por zonas» | Un worktree por builder |
| La CI del PR sale `cancelled` | Un push nuevo, aunque sea de docs, cancela la ejecución en curso por concurrencia | No empujes con la CI corriendo; vigila siempre la última ejecución, la del último SHA |
| Un agente en idle mucho rato | Espera un job cuyo aviso se perdió | Arma tú la espera sobre el job (`gh run watch` en segundo plano) y lee la salida |
| Un runner remoto o un recurso «sin respuesta» | No se sondeó antes de asignar | Preflight (sondear el recurso); si falla, CI del repo con un PR en borrador |
| El auto mode no revisa una llamada a `Agent` porque «un hook cambió el input» | Un hook o plugin reescribe los parámetros del Agent tool (visto el 20-dic-2026: añadía `isolation: "worktree"`) | Pon `isolation: "worktree"` explícito en la llamada: así el hook no la cambia y pasa a la primera (comprobado el 21-dic-2026). Si ya te la bloqueó, repítela exactamente con el input que muestra el error |
| Un agente reabre decisiones tomadas | El brief no las listaba como cerradas | Sección «Decisiones tomadas (no se reabren)» en el brief |
| Un agente quiere usar `git stash` | El stash es común a todos los worktrees y sesiones | Commit WIP; si no hay más remedio, stash con etiqueta y `apply <sha>` |
| Los agentes siguen vivos tras acabar | No se cerraron | `TaskStop(task_id: <name>)`; compruébalo con `ListAgents` |
| El builder entrega sin que el hook lo pare | El control estaba solo en `SubagentStop`, que llega con el informe ya entregado | `PreToolUse` sobre `SubagentHandback` (ya registrado); comprueba que sigue en `settings.json` |
| `git push` falla desde un worktree en `.claude/worktrees/` con «does not appear to be a git repository» | El remoto `origin` está en ruta relativa (`../x.git`) | Remotos en URL o ruta absoluta. El builder no debe cambiar `origin`: la config de remotos es común a todos los worktrees |
