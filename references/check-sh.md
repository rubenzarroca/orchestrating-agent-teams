# `.claude/check.sh`, `.claude/base` y el hook `builder-check`

## Qué hace el hook

`~/.claude/hooks/builder-check/builder_check.py` está registrado dos veces en `~/.claude/settings.json`, con timeout de
1800 s y el envoltorio `run-py.sh`:
- **`PreToolUse` con matcher `SubagentHandback`: es el control que vale.** Salta cuando un agente de tipo `builder`
  (`~/.claude/agents/builder.md`) llama a la herramienta de entrega. Si algo falla, deniega la llamada
  (`permissionDecision: "deny"`) y el builder sigue trabajando. Con cualquier otro agente o herramienta no hace nada.
- `SubagentStop` con matcher `^builder$`, de respaldo. En la prueba real del 21-dic-2026, un SubagentStop bloqueado
  llegó con el informe ya entregado y no hizo seguir al builder.

El hook lee el informe del `tool_input.message` de la entrega (o del último mensaje si salta en el respaldo). Trabaja sobre el repo que nombra la línea `REPO:` del informe.

La **BASE** es la ref que pone `.claude/base` (por ejemplo `origin/feat/integracion`). Si ese fichero no existe, usa
`origin/main` o `origin/master`. Comprueba:

1. árbol limpio (`git status --porcelain` vacío);
2. que no esté en main, master ni HEAD suelto, y que tenga al menos un commit propio frente a la BASE;
3. que exista `origin/<rama>` y la rama no vaya por delante de él. No usa `@{u}`: con
   `git worktree add -b x <wt> origin/main` el upstream queda en `origin/main` y daría falsos bloqueos;
4. que no haya tocado `.claude/check.sh`, `.claude/base`, `scripts/check.sh` ni los briefs `docs/paquetes/` frente a la BASE;
5. que el `check.sh` **de la BASE** (`git show BASE:.claude/check.sh`) salga con 0. Lo corre en el repo del builder,
   con `CHECK_BASE` exportada. Si tarda más de 1500 s, mata el árbol entero de procesos y bloquea. Si no hay check en
   la BASE, solo avisa al usuario.

Si algo falla, deniega la entrega (o bloquea con `{"decision":"block","reason":…}` en el respaldo) y el motivo vuelve al builder. Al cuarto bloqueo deja
pasar y avisa al usuario (`systemMessage`): decide el PM. Cuando el builder pasa, el contador vuelve a 0. El estado
va en `builder-check/estado/<agent_id>.json`; sin `agent_id` no se guarda estado.

Hechos verificados el 20-dic-2026 con una sonda real:
- el `cwd` del evento es el de la sesión del PM, no el del builder; por eso hace falta la línea `REPO:`;
- en la segunda parada (`stop_hook_active: true`) no llega `last_assistant_message`, pero sí `agent_transcript_path`,
  de donde el hook lee el último mensaje;
- los hooks de `settings.json` saltan en todas las sesiones de la máquina, de ahí el matcher por tipo de agente;
- `run-py.sh` convierte cualquier fallo en exit 1, por eso se bloquea por JSON y no con exit 2.

Tests: `uv run --no-project --with pytest pytest ~/.claude/hooks/builder-check/test_builder_check.py` (25, en verde).
Prueba real con un `builder` de verdad (`haiku`, repo de prueba): la primera entrega se denegó por
árbol sucio, rama sin subir y sin commits propios; el builder hizo commit y push; la segunda entrega pasó con el
`check.sh` de la base en verde.

## Lo que pone el PM en la rama base (fase 5), commiteado y subido antes de lanzar builders

`.claude/base`:
```
origin/<rama base o de integración>
```

`.claude/check.sh` debe ser rápido (≤ 25 min); lo que no quepa, a la CI.
```bash
#!/usr/bin/env bash
# DoD de los builders de <feature>. Lo corre el hook builder-check (la versión de la base) al entregar. 0 = todo pasa.
set -euo pipefail
export PYTHONUTF8=1
BASE=${CHECK_BASE:?el hook exporta CHECK_BASE}

# 1. Los tests de aceptación no se tocan (los aprobó el usuario)
if ! git diff --quiet "$BASE"...HEAD -- tests/acceptance/; then
  echo "FAILED: tests/acceptance/ ha cambiado frente a $BASE; esos tests no los edita un builder"; exit 1
fi

# 2. Tests del paquete + aceptación (el comando de CI del repo, acotado)
<uv run --group … python -m pytest -q tests/test_<paquete>.py tests/acceptance/>

# 3. Lint de lo tocado (sin los ficheros borrados)
git diff --name-only --diff-filter=d "$BASE"...HEAD -- '*.py' | xargs -r uvx ruff check

echo OK
```

`"$BASE"...HEAD` (tres puntos) compara desde el punto donde la rama salió de la BASE: solo cuenta lo del builder.

**Con builders en paralelo, cada rama corre solo la aceptación de su paquete.** Los tests de aceptación de los otros
paquetes siguen en rojo hasta que entren, y el hook bloquearía a todos (caso real, 21-dic-2026: los dos builders
bloqueados por los tests del otro). Elige los ficheros por lo que toca la rama:

```bash
cambiados=$(git diff --name-only "$BASE"...HEAD)
acept=""
if grep -qE '^(rc/|config\.toml)' <<<"$cambiados"; then acept="$acept tests/acceptance/test_a1.py"; fi
if grep -qE '^(node/|README\.md)' <<<"$cambiados"; then acept="$acept tests/acceptance/test_a2.py"; fi
uv run --locked pytest -q --ignore=tests/acceptance $acept
```

La aceptación entera se corre al integrar (fase 8).

## Tests pesados en máquinas remotas (para no cargar el portátil)

Los builders piensan y editan en local, pero lo pesado de su check (suite, build, Docker, navegador headless) corre
fuera con un lanzador remoto. El ejemplo usa `rc run`, que sube el árbol, corre el comando y deja `exit_code` y
`log.txt` en `--out`. Comprobado el 21-dic-2026: `rc` sale con 1 si el job falla, sea cual sea su código, y el código
real queda en `exit_code`.

```bash
# dentro de .claude/check.sh, después de la guarda de tests/acceptance/
codigo=""
lanzar() {
  out=$(mktemp -d)          # fuera del repo: una carpeta de salida dentro ensucia el árbol y el hook bloquea
  rc run --profile <perfil> --need-gb 8 --git --in . --out "$out" -- \
    sh -c 'uv run --locked pytest -q tests/test_<paquete>.py tests/acceptance/' || true
  f=$(find "$out" -name exit_code | head -1)      # con --out, rc no lo deja en "$out"/<id>/: búscalo
  if [ -n "$f" ]; then codigo=$(tr -d '\r' < "$f"); fi
  l=$(find "$out" -name log.txt | head -1)
  if [ -n "$l" ]; then tail -40 "$l"; fi
  rm -rf "$out"
}
lanzar
if [ -z "$codigo" ]; then sleep 10; lanzar; fi     # el sondeo falla a ratos por Wi-Fi: un reintento, no más
[ "$codigo" = "0" ] || { echo "FAILED: tests remotos con exit '${codigo:-sin resultado}'"; exit 1; }
echo OK
```

- Nunca te fíes solo del código de salida del lanzador: lee el `exit_code` del job.
- Si no hay `exit_code`, el job no llegó a correr (máquinas sin hueco o inalcanzables): reintenta una vez y, si
  sigue sin resultado, falla. No lo des por bueno. (Visto el 21-dic-2026: un sondeo dijo «ninguna responde» y el
  siguiente, segundos después, vio las dos máquinas libres.)
- Sondea las máquinas en el preflight (`rc flota status`). Fuera de su red, el check fallará en todos los builders.
- `.env` y credenciales, nunca al lanzador: que estén en `.gitignore` (con `--git` no viajan).
- Lo que use Docker en la máquina remota: `--memory` en cada contenedor y sin puertos fijos.

## Si los tests necesitan infraestructura que no hay en local

Por ejemplo una base de datos o Docker que no caben en el portátil. Entonces el check espera a la CI del commit exacto y lee la línea
de resumen. Nunca te fíes del código de salida de un wrapper.

```bash
sha=$(git rev-parse HEAD); id=""
for _ in $(seq 1 30); do   # el run del push puede tardar en aparecer
  id=$(gh run list --commit "$sha" --workflow ci --limit 1 --json databaseId -q '.[0].databaseId')
  [ -n "$id" ] && break; sleep 10
done
[ -n "$id" ] || { echo "FAILED: no hay ejecución de CI para $sha (¿has hecho push?)"; exit 1; }
gh run watch "$id" >/dev/null 2>&1 || true
log=$(gh run view "$id" --log | sed -E 's/^[^\t]*\t[^\t]*\t[^ ]+Z //')   # quita «job, paso, timestamp»
if grep -qE '^OK( |\(|$)' <<<"$log" && ! grep -q '^FAILED' <<<"$log"; then echo OK
else grep -E '^(FAIL|ERROR): |^Ran ' <<<"$log"; exit 1; fi
```
