# Árbol de decisión

```
¿Cuál es el cuello de botella?
├── Nada: es una tarea concreta y sé hacerla → hazla tú (sin agentes)
├── LEER mucho para sacar una conclusión (varios ficheros, repos, docs)
│   └── Explore (o claude-code-guide para la doc de Claude Code), en paralelo si son independientes
├── CONSTRUIR algo multi-fichero, multi-repo o que toca producción
│   └── Flujo spec → build (SKILL.md §3): decisiones → mapa → spec → red-team → aceptación → builders → revisión → integración
├── VER lo que se me escapa (revisión, hipótesis rivales, diagnóstico difícil)
│   └── Agentes con nombre por lente, que se desafían por SendMessage (3-5)
└── ESCALA: decenas de agentes, fan-out sobre muchos ítems, o una orquestación que quiero repetir
    └── Workflow (solo con opt-in explícito del usuario; carga antes la skill workflow-authoring)
```

## Guardarraíles

- **¿Editan los mismos ficheros?** Entonces van en secuencia, o cada uno en su worktree con merge tuyo. Dentro de un
  mismo worktree no hay bloqueo de ficheros: el último que escribe gana.
- **¿Depende B del resultado de A?** Secuencia. Lanzarlos en paralelo «para ganar tiempo» acaba en retrabajo.
- **¿Cuántos a la vez?** 2-4 builders y 3-5 lentes. Más que eso sin Workflow cuesta más de lo que aporta.
- **¿Qué modelo?** El de la sesión para construir y verificar; `haiku` para tareas mecánicas y sondas; `fable` solo
  donde el criterio importe (decisiones abiertas, red-team difícil). No subas de modelo por defecto.

## Coste orientativo

| Montaje | Tokens frente a hacerlo tú |
|---|---|
| 1 Explore | ~1,2× |
| 2-3 Explore en paralelo | ~1,5-2× |
| Flujo spec → build con 4 builders | ~2-4× (lo paga el retrabajo que se evita) |
| 3-5 agentes de perspectiva que hablan entre sí | ~3-10× |

## Fork o agente nuevo

- **`fork`**: hereda tu contexto. Sirve para trabajo lateral que necesita todo lo que ya sabes. No sirve para revisar
  (está anclado a tu conclusión) ni para el red-team.
- **Agente nuevo**: arranca de cero. Hace falta escribirle un brief completo, pero es la única forma de tener una
  mirada que no herede tus sesgos.
