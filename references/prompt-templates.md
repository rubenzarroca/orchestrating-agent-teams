# Plantillas

Rellena los `<…>`. Cada plantilla de agente responde a las cinco preguntas del brief: qué rol tiene, cuál es su
alcance, qué contexto verificado necesita, qué salida se espera y cuándo está hecho. El agente arranca sin tu
conversación: lo que no esté escrito, no lo sabe.

## Spec (la escribes tú, fase 2)

```markdown
# <Fase/feature> · spec de construcción
El porqué y las decisiones están en <relevo>. Si el código y esta spec no cuadran, manda la spec: se corrige aquí
primero, con commit, y luego en el código.

## 1. Recorrido        (diagrama de texto: quién llama a quién, y qué paquete construye cada paso)
## 2. Invariantes      (I1…In: lo que nunca puede pasar; cada uno con su test)
## 3. Contratos        (por endpoint: método, ruta, auth, petición y respuesta en JSON de ejemplo, errores con código)
## 4. Datos            (tablas, colecciones y DocTypes con sus campos; qué NO se guarda nunca)
## 5..n. Por componente (lo que no cabe arriba: página, UI, jobs)
## Infra               (lo que hace el PM: DNS, secretos, despliegues)
## Paquetes y DoD      (tabla: paquete | repo/rama | DoD verificable, con el comando o el test que lo demuestra)
Fuera de alcance: …
```

Reglas:
- Cada cifra de negocio cita su fuente (cláusula, campo o función).
- Cada nombre de API sale de los tipos instalados, no de memoria.
- Los ejemplos tienen que ser válidos: identificadores con su dígito de control correcto, JSON que parsea.

## Red-team de la spec (fase 3)

```
subagent_type: general-purpose (sin contexto previo; NO un fork)

Eres revisor adversarial de una spec que van a construir varios agentes. No has visto cómo se escribió, y es a
propósito. No propongas diseño: busca lo que hará fallar la construcción o el negocio. Lee:
- la spec: <ruta>
- la fuente de negocio: <contrato/plantilla/función que fija importes y reglas, con ruta>
- el SDK instalado: <ruta a site-packages/<lib> o node_modules/<lib>> (versión <x>)

Comprueba y devuelve cada hallazgo con CITA LITERAL de la spec y de la fuente:
1. Cada número o regla de cobro → ¿coincide con la fuente? (cantidades, multiplicadores, IVA, redondeos, plazos).
2. Texto vs ejemplos: ¿dicen lo mismo? (máscaras, formatos, JSON; ¿son válidos los ejemplos?)
3. Cada nombre de API, parámetro o evento → ¿existe tal cual en los tipos instalados? (grep, cita fichero:línea).
4. Cabeceras y políticas transversales (CSP, Referrer-Policy, CORS, cookies, auth, rate limit) cruzadas con cada
   flujo del recorrido: ¿alguna rompe un flujo en un navegador o cliente real?
5. Invariantes: ¿alguno se contradice con un contrato o no tiene forma de comprobarse?
Formato: tabla | # | severidad (bloquea / corrige / menor) | cita spec | cita fuente | por qué falla |.
Sin hallazgos de estilo. Si algo no lo puedes comprobar, dilo y di qué haría falta.
```

## Tests de aceptación (fase 4)

```
subagent_type: general-purpose   (no builder: a los builders se les prohíbe tocar tests/acceptance; worktree propio, rama <base>)

Escribe los tests de aceptación de <spec>, ANTES de que exista el código. Van en <tests/acceptance/…> y deben
fallar hoy por la razón correcta: falta la funcionalidad, no un import roto (eso se arregla con stubs mínimos).
- Uno por invariante (I1…In).
- Uno por cada cifra o regla de negocio, con el valor esperado calculado a mano desde <fuente>. Ejemplo: cuota por
  unidad × 2 unidades = 2 × importe.
- Uno por contrato: petición de ejemplo → respuesta y códigos de error.
- Si hay página o UI: un e2e del flujo real en navegador headless (envío del formulario incluido).
- Prefiere los tests difíciles de engañar: e2e, de propiedades (entradas generadas) y diferenciales (código viejo
  frente a nuevo, en migraciones). Pocos y legibles: el usuario tiene que poder revisarlos enteros.
No implementes nada fuera de los tests. Informe: lista de tests → invariante o regla que cubre, y salida en rojo.
```

El usuario aprueba la lista antes de lanzar los builders. Desde ese momento, `check.sh` falla si cambia `tests/acceptance/`.

## Builder (fase 6)

El brief va en `docs/paquetes/<paquete>.md`, commiteado en la rama base. La llamada queda así:

```
subagent_type: builder
name: <a1-api>            (para poder continuarlo con SendMessage)
isolation: worktree       (ponlo siempre explícito; el worktree sale del repo de la sesión)
prompt: Eres el builder del paquete A1. En tu worktree aislado, lo primero:
        git fetch -q origin && git checkout -q -B <rama-A1> origin/<base>
        Luego lee entero docs/paquetes/A1.md y cúmplelo. Sube con git push -u origin HEAD.
```

Contenido de `docs/paquetes/A1.md`:

```markdown
Eres el builder del paquete **<A1>** de <feature>. Trabajas SOLO en <worktree> (rama <rama>).
**Lee primero, entero:** <spec> §<…> y la fila <A1> de «Paquetes y DoD» (tu DoD).
**Contexto verificado (fichero:línea):** <hechos del mapa: funciones que reutilizar, patrones que copiar, tests y
fixtures que ya existen, versión del SDK>.
**Decisiones tomadas (no se reabren):** <lista>.
**Fuera de tu alcance:** <ficheros/paquetes de otros>; `tests/acceptance/**`.
**Tests:** `<comando rápido>` mientras iteras; `.claude/check.sh` antes de entregar (el hook lo vuelve a correr).
**Recursos:** <runners/CI/credenciales de test: cómo, y qué NO tocar (live, secretos, despliegues)>.
Si algo del código o de la API real choca con la spec, para y explícalo con fichero:línea y tu propuesta.
Si te falta algo que no puedes conseguir (acceso, un servicio, un test que parece mal), sube lo que tengas y di qué te
bloquea, en vez de rodearlo. Las decisiones pequeñas son tuyas: decide y commitea según avanzas.
**Informe (≤ 400 palabras):** ficheros, la salida real del check (copiada, no resumida), SHA, desviaciones con su porqué, y en la última
línea `REPO: <ruta absoluta del worktree>`.
```

## Revisor independiente (fase 7)

```
subagent_type: feature-dev:code-reviewer   (o general-purpose sin contexto)

Revisa el diff <base>..<rama> de <repo> contra la spec <ruta>. No sabes nada de cómo se construyó, y es a propósito.
Busca: invariantes que el código no cumple, contratos que no coinciden con la spec (campos, códigos, firmas), datos
sensibles que se guardan o se registran, caminos de error que dejan el sistema a medias, y tests que no prueban lo
que dicen. Cada hallazgo con fichero:línea, la cita de la spec y un escenario concreto que falla. Sin estilo.
```

Después, un segundo agente fresco verifica cada hallazgo contra el código antes de arreglarlo: los revisores también
inventan. Arregla los que se sostienen y para ahí: una ronda. Estilo, como mucho 5 hallazgos «menor».

## Mapa de solo lectura (fase 1)

```
subagent_type: Explore

Solo lectura. Repo: <ruta> (lee de <rama>). Objetivo: voy a escribir una spec para <…>. Mapea con precisión
(fichero:línea) y devuelve un informe de ≤ 900 palabras con: <10 preguntas concretas: rutas, auth, persistencia,
funciones reutilizables con su firma, tests y cómo se corren, CI, deploy, versiones de SDK, plantillas existentes>.
No propongas diseño: solo hechos con referencias.
```

## Perspectiva: revisión multi-lente / hipótesis rivales

```
name: <lente-seguridad> (uno por lente; 3-5 agentes)

Eres el investigador de la lente <X> sobre <objeto>. Los demás investigadores son <nombres y lentes>. Trabaja solo
con evidencia (fichero:línea, consulta, log). Cuando encuentres algo que apoye o contradiga la hipótesis de otro,
mándaselo con SendMessage, con la evidencia. Entrega: hallazgos con evidencia y confianza, y qué refutaste de los
demás.
```

El PM sintetiza solo cuando todos han entregado, y cierra cada agente con `TaskStop`.
