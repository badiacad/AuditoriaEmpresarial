# AuditoriaEmpresarial – instrucciones del proyecto

Las reglas del equipo (puertas, roles senior, delegación con chat nuevo y
contexto justo, revisiones) viven en las skills `workflow-aprobacion`,
`prompt-codigo` y `pipeline-revisiones`. Aquí solo va lo específico del proyecto.
Responde en español.

## Punto de entrada
`docs/context.md` (estado, decisiones del usuario, siguiente paso). Stack:
`docs/tech-stack.md`. Arquitectura: `docs/decisions.md` (ADR-001 y siguientes).

## Agentes del proyecto
`.claude/agents/` contiene `developer`, `reviewer`, `security-auditor` y
`quality-guardian` (mismas definiciones que las skills de `docs/skills/`).

## Reglas específicas de AuditoriaEmpresarial
- Todo el núcleo (`nucleo-auditorias`) se trata como **troceo de seguridad**:
  developer y security-auditor con `opus`.
- Al security-auditor se le pasan siempre, por ruta, las reglas que afecten:
  aislamiento multi-tenant (RLS), autorización de alcance obligatoria antes de
  cualquier escaneo, registro de actividad inmutable y sandbox de código no
  confiable (ADR-001).
- La IA nunca decide sola un cumplimiento: siempre valida un auditor humano.
- Nunca commit, push ni PR sin petición explícita del usuario.
