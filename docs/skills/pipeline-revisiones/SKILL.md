---
name: "pipeline-revisiones"
description: "Tras implementar cada troceo, lanza en paralelo tres revisores senior independientes (reviewer, security-auditor, quality-guardian), cada uno en un chat nuevo con solo el contexto justo; verifica sus hallazgos y cierra el troceo."
---

# Pipeline de revisiones post-troceo

Obligatorio después de cada troceo implementado, salvo que el usuario diga explícitamente "sin revisiones". Lo ejecuta el chat principal (ingeniero de software / arquitecto senior).

## Paso 1 – Tests (con evidencia)
- El troceo trae tests significativos: caso feliz, bordes y errores.
- Ejecutarlos tú y reportar comando + resultado real (pass/fail y nº de tests). Nunca "debería funcionar".
- Si fallan: nuevo `developer` con el fallo (skill `workflow-aprobacion`) antes de pasar al paso 2.

## Paso 2 – Revisores senior en paralelo
Lanzar a la vez **tres agentes nuevos** (herramienta Agent, uno por revisor, en el mismo mensaje):

| Revisor | Rol senior | Definición | `model` |
|---|---|---|---|
| reviewer | ingeniero senior de code review (corrección) | `agents/reviewer.md` | `haiku` |
| security-auditor | pentester / AppSec senior, checklist de 15 bloques (inyección SQL y demás, DoS, SSRF, authz, etc.) | `agents/security-auditor.md` | `sonnet`; `opus` en troceos de seguridad (PIN, auth, permisos, datos sensibles) |
| quality-guardian | arquitecto / tech lead senior (diseño y calidad) | `agents/quality-guardian.md` | `haiku` |

No usar `fable` para security-auditor: lleva salvaguardas extra en ciberseguridad que pueden recortar la auditoría. Solo cambiar de modelo si el usuario lo pide.

### Cómo lanzar cada revisor
- Si el proyecto tiene `.claude/agents/<revisor>.md` (o el usuario en `~/.claude/agents/`): usar ese `subagent_type` y enviar solo el paquete.
- Si no: agente general nuevo cuyo mensaje es **el cuerpo de `agents/<revisor>.md` de esta skill** (sin la cabecera `---`) seguido del paquete. El rol, la checklist y el formato de salida viven en ese fichero; no reescribirlos.

### Regla de delegación (obligatoria)
- Cada revisión es un **chat nuevo**: agente nuevo; nunca `fork` (hereda la conversación) ni SendMessage a uno anterior. Al devolver el veredicto su chat queda **cerrado**; otra vuelta = agente nuevo con contexto mínimo otra vez.
- **Contexto justo**, rutas en vez de copias; pegar solo el diff del troceo y textos cortos que no estén en disco. Nunca historial, memoria del usuario ni otros troceos.
- Paquete por revisor:
  - Todos: ruta `docs/tech-stack.md` (fuente única del stack; lo leen ellos).
  - reviewer: objetivo + criterio de aceptación, rutas cambiadas + diff, comando de tests y resultado.
  - security-auditor: lo del reviewer + rutas de las reglas/ADR de seguridad que afecten y de `docs/business-logic.md` si el troceo toca reglas de negocio.
  - quality-guardian: objetivo, rutas cambiadas + diff (convenciones y arquitectura: `docs/tech-stack.md`, `docs/decisions.md`).
- Antes de lanzar: ¿falta algo sin lo que tendría que adivinar? añadirlo; ¿sobra algo que no usará? quitarlo.
- Los revisores **no editan código**: solo reportan, en español, concisos y sin alabanzas.

## Paso 3 – Cierre
- Comprobar cada hallazgo contra el código antes de aceptarlo (descartar falsos positivos explicando por qué).
- CRÍTICO / crítico / bloqueante → nuevo `developer` solo con esos hallazgos y repetir el pipeline con revisores nuevos.
- Lo no bloqueante → apuntarlo como deuda en `docs/context.md`.
- Marcar el troceo `hecho` en `docs/roadmap.md` solo con tests en verde y los tres veredictos sin bloqueantes, y resumir al usuario: tests, veredictos y deuda anotada.
