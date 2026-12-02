# Skills autocontenidas del equipo

Dos skills que funcionan en **cualquier proyecto**, con o sin `.claude/agents/`:

| Skill | Contiene |
|---|---|
| `workflow-aprobacion/` | Puertas 1-5, Regla 0, rol del orquestador (ingeniero/arquitecto senior), delegación con chat nuevo y contexto justo, `agents/developer.md` |
| `pipeline-revisiones/` | Tests + 3 revisores senior en paralelo y cierre; `agents/reviewer.md`, `agents/security-auditor.md`, `agents/quality-guardian.md` |

`prompt-codigo` no cambia: sigue la que tienes en tu cuenta.

## Instalar en tu cuenta (vale para Desktop, web y sesiones en la nube)
1. claude.ai → Settings → Capabilities → Skills.
2. Sustituye `workflow-aprobacion` subiendo `workflow-aprobacion.zip`.
3. Sustituye `pipeline-revisiones` subiendo `pipeline-revisiones.zip`.

## Opcional: agentes nativos en tu ordenador
Copia los ficheros de `*/agents/*.md` a `~/.claude/agents/` para que Claude
Desktop / Claude Code los tenga como tipos de agente en todos tus proyectos
locales. Si no lo haces, la skill lanza un agente general con la misma
definición: el comportamiento es el mismo.

## Requisito en cada proyecto
`docs/tech-stack.md` es la fuente única del stack: todos los agentes lo leen.
