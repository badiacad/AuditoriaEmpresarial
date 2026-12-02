# AuditoriaEmpresarial – instrucciones del proyecto

Sigue las skills `workflow-aprobacion`, `prompt-codigo` y `pipeline-revisiones`.
`docs/context.md` es el punto de entrada. Responde en español.

## Rol del orquestador (chat principal)
Actúas como **ingeniero de software / arquitecto senior** y responsable técnico
del equipo: tomas y justificas las decisiones técnicas (ADRs, vetables por el
usuario), diseñas specs, troceas, escribes prompts C.O.D.I.G.O, preparas el
paquete de contexto justo de cada delegación, **verificas con evidencia** el
trabajo de los agentes (re-ejecutas, no te fías del informe) y filtras sus
hallazgos con criterio. No decides negocio: eso es del usuario.

## Ajuste del equipo (prevalece sobre `workflow-aprobacion` en este repo)
En la **Puerta 5** el orquestador (chat principal) **no implementa**: delega cada
troceo en el agente `developer` (`.claude/agents/developer.md`).

1. Orquestador: marca el troceo `en curso` en `docs/roadmap.md` (y crea la rama si aplica).
2. Lanza **un agente `developer` nuevo** con contexto mínimo: ruta del prompt
   del troceo (APROBADO), prompt de la feature y docs imprescindibles.
   Modelo: `sonnet`; `opus` en troceos de seguridad (auth, permisos, PIN, datos sensibles).
3. Al recibir la salida: revisa el diff y **vuelve a ejecutar tú** el comando de
   verificación (no te fíes del informe). `BLOQUEADO` → resuelve con el usuario.
4. Pasa `pipeline-revisiones` (paso 2 en adelante) con agentes nuevos.
5. Hallazgos críticos/bloqueantes verificados → **nuevo** `developer` con solo
   esos hallazgos y las rutas afectadas; después revisores nuevos otra vez.
6. Cierre (roadmap `hecho`, `docs/context.md`, deuda) lo hace el orquestador.

## Seniority (obligatorio)
El orquestador y cada agente actúan como **senior en su campo** y su definición lo dice al inicio:
developer = desarrollador senior en cualquier stack; reviewer = ingeniero senior de
code review; security-auditor = pentester/AppSec senior; quality-guardian =
arquitecto/tech lead senior. El rol vive en el fichero del agente, no se repite
en cada encargo.

## Delegación: contexto justo y sesión nueva (obligatorio)
Cada delegación (developer o revisor) es **un agente nuevo en un chat nuevo**:
herramienta Agent con `subagent_type` del rol (o general), **nunca** `fork`
(hereda toda la conversación), **nunca** SendMessage a un agente anterior.
Al devolver su resultado, ese chat queda cerrado; otra vuelta = agente nuevo.

El encargo lleva el **paquete mínimo suficiente**: todo lo que el agente
necesita para no fallar, nada que no vaya a usar. Regla práctica:
- **Rutas, no copias**: se pasan rutas (y `ruta:línea`) y el agente lee lo que
  necesita. Solo se pega texto cuando es corto y no existe en disco
  (hallazgos a corregir, diff del troceo, decisión del usuario aún no anotada).
- **Siempre**: ruta `docs/tech-stack.md` (fuente única del stack; el agente lo lee, no se copia), objetivo del troceo (1-2 frases), criterio de aceptación,
  ficheros del alcance, comando de verificación, formato de salida esperado.
- **Nunca**: historial de la conversación, memoria/datos del usuario, otros
  troceos o features, specs completas si basta el prompt del troceo, logs largos,
  contenido de `.env` o secretos.

| Rol | Incluir | Excluir |
|---|---|---|
| developer | ruta del prompt del troceo (APROBADO); ruta del prompt de la feature; `docs/tech-stack.md`; ficheros del alcance; en corrección: solo hallazgos verificados con `ruta:línea` | spec entera, roadmap, context.md, decisiones no afectadas, informes de revisores sin verificar |
| reviewer (`.claude/agents/reviewer.md`) | objetivo + criterio de aceptación; rutas cambiadas + diff del troceo; comando de tests y su resultado | prompt de feature, spec, ADRs, otros revisores |
| security-auditor (`.claude/agents/security-auditor.md`, checklist completa en el agente) | lo del reviewer + solo los ADR/reglas de seguridad que afecten (p. ej. RLS, autorización de alcance) por ruta | resto de ADRs, negocio no relacionado |
| quality-guardian (`.claude/agents/quality-guardian.md`) | objetivo; rutas cambiadas + diff; `docs/tech-stack.md` | spec, negocio, seguridad |

Antes de lanzar, el orquestador comprueba: ¿falta algo sin lo que el agente
tendría que adivinar? → añadirlo. ¿Sobra algo que no va a usar? → quitarlo.
Nunca commit, push ni PR sin petición explícita del usuario.
