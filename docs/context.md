# Contexto – AuditoriaEmpresarial

## Objetivo (palabras del usuario, 2026-12-02)
App para auditar empresas: comprobar si sus aplicaciones pasan protocolos de
seguridad y cumplen el diseño propio de un ingeniero de software.

## Estado
- Repo vacío (sin commits). Rama: `ccr-f7cc4407-zdueq5`.
- Fase: Puerta 1 – spec DRAFT de `nucleo-auditorias`. Nada implementado.
- Equipo y reglas de delegación (ADR-002 a 004) subidos a la rama.

## Decisiones / respuestas del usuario
1. **Fuentes a auditar** (2026-12-02): las tres vías combinadas:
   - App desplegada (URL): análisis dinámico.
   - Código fuente (repo): análisis estático.
   - Ejecutable/binario: ingeniería inversa.
   Sobre todas se comprueba: requisitos de seguridad, buenas prácticas, clean code,
   patrones de diseño y normativas de ciberseguridad.
   - Riesgo anotado: escaneo dinámico e ingeniería inversa exigen autorización
     expresa del cliente (alcance firmado) → requisito a recoger en la spec.
2. **Normativas v1** (2026-12-02): OWASP (ASVS / Top 10 / MASVS), ENS, ISO 27001 / NIS2,
   RGPD / LOPDGDD.
   - Nota: ISO 27001, NIS2, ENS y RGPD tienen mucha parte organizativa no
     automatizable → probablemente combinar comprobaciones automáticas + checklist
     manual con evidencias → resuelto en la respuesta 3.
3. **Controles no automatizables** (2026-12-02): Automático + IA. Escaneos para lo
   técnico; para lo organizativo el cliente sube documentos (políticas,
   procedimientos) y la IA propone el grado de cumplimiento, que **valida el
   auditor humano** (la IA no decide sola).
4. **Calidad / diseño de software v1** (2026-12-02): las cuatro dimensiones:
   - Métricas de código (complejidad, duplicación, tamaño, smells, cobertura).
   - Arquitectura y SOLID (acoplamiento, ciclos, capas, patrones).
   - Dependencias y mantenimiento (obsoletas, CVE, licencias, salud del repo).
   - Revisión con IA tipo ingeniero senior, con explicaciones y sugerencias.
5. **Usuarios** (2026-12-02): v1 = consultora multi-cliente (datos aislados por
   empresa; auditores validan; el cliente ve informes y sube documentos).
   Uso interno = caso de un solo cliente (sin desarrollo extra).
   Autoservicio (registro público, pagos, autovalidación) → fase 2, fuera de v1.
6. **Backend** (2026-12-02): Python + FastAPI.
7. **Frontend** (2026-12-02): Vue + TypeScript.
8. **Proveedor IA** (2026-12-02): configurable por cliente. Interfaz común
   (puerto/adaptador) con al menos: Claude API (nube) y modelo local
   (on-premise). Cada cliente elige; registrar el consentimiento de envío a nube.
9. **Entregables** (2026-12-02): los cuatro, seleccionables por auditoría según
   lo que pida el cliente: dashboard web, informe PDF firmado por el auditor,
   matriz de cumplimiento control a control, export técnico (SARIF/JSON/CSV).
10. **Enfoque** (2026-12-02): el usuario pide diseñar "lo más profesional",
    como arquitecto de software, no pensando en una v1 mínima.
    Propuesta de arquitectura en `docs/decisions.md` ADR-001.
11. **Rol** (2026-12-02): "De ahora en adelante, actúa como un ingeniero de
    software". Interpretación aplicada: las decisiones **técnicas** las toma
    Claude justificadas en ADRs (el usuario puede vetarlas); las de **negocio**
    y las aprobaciones de puertas siguen siendo del usuario.
    → ADR-001 pasa a ACEPTADO por delegación técnica.
12. **Equipo** (2026-12-02): añadir agente `developer` que implemente los troceos
    (ADR-002). Equipo: developer + reviewer + security-auditor + quality-guardian;
    el chat principal orquesta. Ver `CLAUDE.md` y `.claude/agents/developer.md`.
13. **Delegación** (2026-12-02): cada delegación en sesión/chat nuevo y con el
    contexto justo y necesario, ni de más ni de menos (ADR-003, tabla por rol
    en `CLAUDE.md`).
14. **Seguridad** (2026-12-02): el security-auditor debe verificar cualquier
    vulnerabilidad (inyección SQL, DoS, etc.) → ADR-004,
    `.claude/agents/security-auditor.md`.
15. **Seniority** (2026-12-02): cada agente actúa como senior en su campo →
    ADR-005; creados `reviewer` y `quality-guardian` como agentes.
    Incluido el orquestador (Claude): ingeniero de software / arquitecto senior.
    El developer es senior en cualquier stack (no atado a uno concreto).
16. **Stack** (2026-12-02): se define en `docs/tech-stack.md` (fuente única);
    los agentes lo leen de ahí. En el encargo solo va la ruta, no el contenido.
    (Sustituye la idea previa de pasarlo en cada delegación.)
17. **Skills globales** (2026-12-02): skills autocontenidas en `docs/skills/`
    (ZIP para subir a claude.ai) para usar el equipo en todos los proyectos.
    `CLAUDE.md` reducido a reglas específicas de este proyecto.

## Pendientes
- Aprobar spec `docs/specs/nucleo-auditorias.md` y resolver sus dudas de negocio.

## Siguiente paso
Revisión del usuario de la spec DRAFT `nucleo-auditorias` (Puerta 1).
