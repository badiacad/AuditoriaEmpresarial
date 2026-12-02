# Prompt para retomar AuditoriaEmpresarial en Claude Desktop

> Copia todo lo que hay debajo de la línea y pégalo en un chat nuevo de Claude
> Desktop (Claude Code) abierto sobre la carpeta del repo `AuditoriaEmpresarial`.

---

Retomamos el proyecto **AuditoriaEmpresarial**. Trabaja con mis skills
`workflow-aprobacion`, `prompt-codigo` y `pipeline-revisiones` (cárgalas antes de
nada) y actúa como **ingeniero de software / arquitecto**: las decisiones técnicas
las tomas tú y las justificas en `docs/decisions.md` (yo puedo vetarlas); las de
negocio y las aprobaciones de cada puerta son mías. Responde en español, corto y
directo, citando `ruta:línea`.

## 1. Carga el contexto
1. Comprueba si existe `docs/` en el repo (rama `ccr-f7cc4407-zdueq5`; si no
   está en local, haz `git fetch origin ccr-f7cc4407-zdueq5` y míralo ahí).
2. Si existe, lee en este orden y trátalo como fuente de verdad:
   `docs/context.md`, `docs/business-logic.md`, `docs/tech-stack.md`,
   `docs/decisions.md`, `docs/roadmap.md`, `docs/specs/nucleo-auditorias.md`.
3. Si **no** existe, recréalo a partir del resumen de la sección 2 (sin añadir
   nada que no esté ahí) y enséñame la lista de ficheros creados.

## 2. Resumen del estado (por si falta `docs/`)
**Objetivo:** app para que una consultora audite las aplicaciones de empresas
cliente: seguridad, normativas y calidad de diseño de software.

**Decisiones del usuario:**
1. Fuentes: URL desplegada (dinámico), repositorio (estático) y ejecutable
   (ingeniería inversa). Escaneo dinámico e IR exigen autorización expresa del cliente.
2. Normativas: OWASP ASVS / Top 10 / MASVS, ENS, ISO 27001, NIS2, RGPD/LOPDGDD.
3. Controles organizativos: el cliente sube documentos, la IA propone el
   cumplimiento y **el auditor humano valida** (la IA nunca decide sola).
4. Calidad: métricas de código, arquitectura y SOLID, dependencias y
   mantenimiento, revisión con IA tipo ingeniero senior.
5. Usuarios: consultora multi-cliente con datos aislados por empresa; uso interno
   = un solo cliente; autoservicio en fase 2 (fuera por ahora).
6. Backend Python + FastAPI. 7. Frontend Vue + TypeScript.
8. IA configurable por cliente: Claude API (nube) o modelo local, con
   consentimiento registrado.
9. Entregables seleccionables por auditoría: dashboard, PDF firmado por el
   auditor, matriz de cumplimiento, export técnico (SARIF/JSON/CSV).
10. Diseñar lo más profesional, no un MVP.
11. Claude actúa como ingeniero: decisiones técnicas delegadas.

**ADR-001 (ACEPTADO):** Kubernetes + Helm (mismo chart para SaaS en UE y
on-premise/air-gapped), Terraform, Argo CD. Plano de control (API, front,
orquestador) separado del plano de ejecución (escáneres e IA como jobs
efímeros vía cola NATS o RabbitMQ). Sandbox con gVisor y Kata/Firecracker,
NetworkPolicy deny-all y egress solo a la URL autorizada. PostgreSQL con RLS por
tenant, objetos S3/MinIO cifrados con clave por cliente. Keycloak (OIDC, MFA,
RBAC), Vault, mTLS, registro de actividad inmutable, firma de imágenes y SBOM
propios. IA tras el puerto `LLMProvider`. Observabilidad con OpenTelemetry,
Prometheus, Grafana y Loki. Backend hexagonal.

**Roadmap de features:** 1 nucleo-auditorias, 2 plataforma-ejecucion,
3 analisis-codigo, 4 analisis-dinamico, 5 analisis-binarios, 6 ia-revision,
7 marcos-cumplimiento, 8 entregables, 9 despliegue.

**Spec `nucleo-auditorias` (DRAFT, Puerta 1):** tenants y su configuración,
usuarios y roles vía Keycloak (`admin_consultora`, `auditor`, `cliente`),
activos (`url`, `repositorio`, `binario`), auditorías con los estados
`borrador → pendiente_autorizacion → autorizada → en_ejecucion → en_revision →
cerrada` (+ `cancelada`). Ninguna auditoría pasa a ejecución sin una
autorización de alcance firmada y vigente. Registro de actividad append-only
con hash encadenado. Tests de aislamiento entre tenants. Fuera de alcance:
escaneos, IA, informes, frontend y despliegue K8s.

**Dudas de negocio pendientes de la spec (de una en una):**
1. ¿La autorización de alcance basta con un PDF firmado fuera de la plataforma,
   o hay que integrar firma electrónica (FNMT/eIDAS) en la app?
2. ¿Caduca la autorización (ventana de fechas de escaneo)?
3. ¿El cliente necesita varios roles (solo lectura vs. sube documentos)?
4. ¿Retención por defecto de código/binarios tras cerrar la auditoría?

## 3. Siguiente paso
- Hazme la **duda 1** y espera la respuesta. Anota cada respuesta en
  `docs/context.md` y en la spec antes de pasar a la siguiente duda.
- Con las 4 dudas resueltas, deja la spec lista y **espera mi aprobación**
  (Puerta 1). Luego sigue con las puertas 2 a 5 sin saltarte ninguna.
- En la implementación delega cada troceo en el agente `developer` (`.claude/agents/developer.md`, ver `CLAUDE.md`) y después pasa `pipeline-revisiones` con mi
  equipo (reviewer, security-auditor y quality-guardian en agentes nuevos y en
  paralelo). Como el núcleo toca auth, permisos y datos sensibles,
  security-auditor va con Opus.
- Nunca hagas commit, push ni PR sin que te lo pida.
