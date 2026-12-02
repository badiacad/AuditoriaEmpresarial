---
name: "pipeline-revisiones"
description: "Tras implementar cada troceo, lanza en paralelo revisores independientes (reviewer, security-auditor, quality-guardian), cada uno en un chat nuevo con solo el contexto necesario."
---

# Pipeline de revisiones post-troceo

Obligatorio después de cada troceo implementado, salvo que el usuario diga explícitamente "sin revisiones".

## Paso 1 – Tests (los hace Claude, con evidencia)
- Escribir o ajustar tests significativos: caso feliz, bordes y errores.
- Ejecutarlos y reportar comando + resultado real (pass/fail y nº de tests). Nunca "debería funcionar".
- Si fallan, corregir antes de pasar al paso 2.

## Paso 2 – Revisores independientes en paralelo
Lanzar a la vez **tres agentes nuevos** (herramienta Agent, uno por revisor, en el mismo mensaje), cada uno con su `model` (perfil ahorro, aprobado por el usuario):

| Revisor | `model` |
|---|---|
| reviewer | `haiku` |
| security-auditor | `sonnet`; `opus` en troceos de seguridad (PIN, auth, permisos, datos sensibles) |
| quality-guardian | `haiku` |

No usar `fable` para security-auditor: lleva salvaguardas extra en ciberseguridad que pueden recortar la auditoría. Solo cambiar de perfil si el usuario lo pide.

### Regla de delegación (obligatoria)
- Cada revisión es un **chat nuevo**: un agente nuevo (herramienta Agent, nunca `fork`, que hereda la conversación), nunca reutilizar ni continuar uno anterior (nada de SendMessage).
- Contexto **justo**: rutas en vez de copias; pegar solo el diff del troceo y textos cortos que no estén en disco. Paquete por revisor:
  - Todos: ruta `docs/tech-stack.md` (fuente única del stack; lo leen ellos).
  - reviewer: objetivo + criterio de aceptación, rutas cambiadas + diff, comando de tests y resultado.
  - security-auditor: lo del reviewer + rutas de las reglas/ADR de seguridad que afecten.
  - quality-guardian: objetivo, rutas cambiadas + diff, `docs/tech-stack.md`.
- Antes de lanzar: ¿falta algo sin lo que tendría que adivinar? añadirlo; ¿sobra algo que no usará? quitarlo.
- Pasarle **solo el contexto estrictamente necesario**: objetivo del troceo, criterio de aceptación, rutas de los ficheros cambiados (y el diff o los fragmentos relevantes), y qué debe devolver. Nada de historial de la conversación, memoria del usuario ni otros troceos.
- Cuando el agente devuelve su veredicto, su chat queda **cerrado**: no se le envían más mensajes. Si hace falta otra vuelta, se lanza un agente nuevo con contexto mínimo otra vez.
- Los revisores **no editan código**: solo reportan.

### Encargo de cada revisor
Cada revisor actúa como **senior en su campo** (reviewer: ingeniero senior de code review; security-auditor: pentester/AppSec senior; quality-guardian: arquitecto/tech lead senior). Si el proyecto tiene `.claude/agents/<revisor>.md`, usar ese agente: el rol y el encargo viven allí y no se repiten en el mensaje.

**reviewer** – Corrección: bugs lógicos, casos borde, manejo de errores, condiciones de carrera y si los tests cubren el cambio. No profundizar en seguridad ni estilo. Severidad: crítico / medio / menor, con `fichero:línea` y fix concreto. Si está limpio: "Sin hallazgos".

**security-auditor** – Cualquier vulnerabilidad explotable, recorriendo una checklist completa: inyección (SQL, NoSQL, comandos, plantillas, LDAP, cabeceras, logs, prompt), XSS/CSRF, SSRF, deserialización/XXE, path traversal y subidas, autenticación, autorización (IDOR/BOLA, escalada, fuga entre tenants, mass assignment), denegación de servicio (ReDoS, payloads sin límite, bombas zip/XML, sin timeouts ni rate limit), carreras/TOCTOU, crypto y secretos, exposición de datos, configuración, dependencias, sandbox y lógica de negocio. Si el proyecto tiene `.claude/agents/security-auditor.md`, usar ese agente (la checklist vive allí y no se repite en el encargo). Severidad: CRÍTICO / ALTO / MEDIO / INFO, con `fichero:línea`, ruta de explotación y fix. Sin falsos positivos genéricos. Si está limpio: "Sin hallazgos de seguridad".

**quality-guardian** – Clean code, SOLID pragmático, N+1, bloqueos, duplicación, ficheros/funciones demasiado grandes, estilo del repo. Severidad: bloqueante / mejora / sugerencia, con `fichero:línea` y refactor propuesto; distinguir deuda asumible de bloqueo. Si está limpio: "Sin hallazgos de calidad".

Todos responden en español, concisos y sin alabanzas.

## Paso 3 – Cierre
- Comprobar cada hallazgo contra el código antes de aceptarlo.
- CRÍTICO o bloqueante → corregir y repetir el pipeline (con agentes nuevos).
- Lo no bloqueante → apuntarlo como deuda en `docs/context.md`.
- Marcar el troceo `hecho` en `docs/roadmap.md` solo con tests en verde y los tres veredictos sin bloqueantes, y resumir al usuario: tests, veredictos y deuda anotada.