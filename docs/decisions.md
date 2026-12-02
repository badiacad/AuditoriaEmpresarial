# Decisiones de arquitectura (ADR)

## ADR-001 – Arquitectura objetivo y despliegue
- Estado: ACEPTADO (decisión técnica delegada por el usuario, 2026-12-02; vetable)
- Fecha: 2026-12-02
- Contexto: consultora multi-cliente; análisis de URL, repos y binarios de
  terceros (código no confiable); IA configurable nube/local por cliente;
  normativas ENS, ISO 27001, NIS2, RGPD; el usuario pide diseño profesional,
  no MVP.

### Decisión propuesta
1. **Kubernetes como plataforma única**, distribuida con **Helm chart**:
   - SaaS de la consultora en un cloud con región UE (o CPD propio).
   - Mismo chart instalable on-premise en el cliente (ENS / sector público),
     incluso air-gapped.
   - Infraestructura con **Terraform** y despliegue continuo **GitOps (Argo CD)**.
2. **Plano de control vs. plano de ejecución separados**:
   - Control: API FastAPI, frontend Vue, orquestador de auditorías, informes.
   - Ejecución: escáneres (DAST, SAST, SCA, RE, IA) como **jobs efímeros**
     en un node pool dedicado, sin acceso al plano de control salvo por cola.
3. **Sandbox fuerte para código no confiable**:
   - Runtime **gVisor** (escáneres) y **Kata Containers/Firecracker** (microVM)
     para ejecución/ingeniería inversa de binarios.
   - NetworkPolicy deny-all por defecto; egress solo a la URL autorizada del
     alcance; sin credenciales montadas; FS de solo lectura; límites CPU/RAM/tiempo.
4. **Comunicación asíncrona**: cola de mensajes (NATS JetStream o RabbitMQ)
   entre orquestador y workers; patrón job + estado + reintentos idempotentes.
5. **Datos**:
   - **PostgreSQL** con aislamiento multi-tenant por Row-Level Security.
   - **Almacenamiento de objetos S3-compatible** (MinIO on-prem) cifrado, con
     clave por cliente, para código, binarios, evidencias e informes.
   - Retención y borrado seguro configurables por cliente (RGPD).
6. **Seguridad transversal**:
   - Identidad **OIDC (Keycloak)** con MFA y RBAC (admin, auditor, cliente).
   - Secretos en **HashiCorp Vault** / KMS; mTLS interno (service mesh).
   - **Registro de auditoría inmutable** (quién hizo qué, consentimientos,
     autorización firmada de alcance antes de cualquier escaneo).
   - Firma de imágenes (cosign), SBOM propio y escaneo de la propia cadena de
     suministro (la herramienta debe pasar su propia auditoría).
7. **IA tras un puerto/adaptador** (`LLMProvider`): Claude API o modelo local
   (vLLM en GPU del clúster), elegido por cliente; prompts y respuestas
   trazados; el auditor humano valida siempre.
8. **Observabilidad**: OpenTelemetry + Prometheus + Grafana + Loki; alertas.
9. **Arquitectura del código backend**: hexagonal (dominio puro, puertos,
   adaptadores por escáner/IA/almacenamiento) para añadir normativas y
   herramientas sin tocar el núcleo.

### Consecuencias
- (+) Portabilidad SaaS ↔ on-prem con un único artefacto; aislamiento fuerte;
  escalado horizontal de escaneos; auditable frente a ENS/ISO.
- (−) Mayor complejidad operativa (K8s, Vault, Keycloak, mesh) y coste de
  infraestructura; requiere equipo con experiencia DevSecOps.
- Construcción por fases: la arquitectura objetivo se define completa, pero se
  implementa por troceos (Puerta 3).

### Alternativas descartadas
- Docker Compose en VM: aislamiento y escalado insuficientes como objetivo.
- Cloud gestionado propietario (ECS/Cloud Run): lock-in, impide on-prem/air-gapped.
- Solo on-premise: no escala para una consultora multi-cliente.

## ADR-002 – Implementación delegada en agente `developer`
- Estado: ACEPTADO (petición del usuario, 2026-12-02)
- Decisión: en la Puerta 5 el chat principal orquesta y un agente `developer`
  (`.claude/agents/developer.md`, sonnet; opus en troceos de seguridad)
  implementa cada troceo en un chat nuevo con contexto mínimo. El orquestador
  re-ejecuta la verificación y lanza `pipeline-revisiones`.
- Regla en `CLAUDE.md` (prevalece en este repo). Copia de la skill actualizada
  para la cuenta: `docs/skills/workflow-aprobacion/SKILL.md`.
- Consecuencias: (+) separación implementador/revisor, contexto limpio por troceo.
  (−) más llamadas; el orquestador debe verificar, no confiar en el informe.

## ADR-003 – Contexto justo y sesión nueva por delegación
- Estado: ACEPTADO (petición del usuario, 2026-12-02)
- Decisión: toda delegación = agente nuevo en chat nuevo (nunca `fork` ni
  SendMessage a un agente previo) con un paquete de contexto mínimo suficiente
  definido por rol (tabla en `CLAUDE.md`). Rutas en lugar de copias.
- Consecuencias: (+) menos tokens, sin contaminación entre troceos, revisiones
  independientes. (−) el orquestador debe preparar bien cada paquete; si falta
  algo el agente devuelve `BLOQUEADO` en vez de suponer.

## ADR-004 – Agente security-auditor con checklist exhaustiva
- Estado: ACEPTADO (petición del usuario, 2026-12-02)
- Decisión: `.claude/agents/security-auditor.md` verifica cualquier vulnerabilidad
  con una checklist de 15 bloques (inyección SQL y demás, DoS, SSRF, authz y
  fuga entre tenants, sandbox, lógica de negocio…). Solo lectura; hallazgos con
  `ruta:línea`, vector y fix; sin falsos positivos genéricos.
- La checklist vive en el agente, no en cada encargo (coherente con ADR-003).
- Modelo: sonnet por defecto; opus en troceos de seguridad (todo el núcleo).

## ADR-005 – Todos los agentes actúan como senior en su campo
- Estado: ACEPTADO (petición del usuario, 2026-12-02)
- Decisión: el orquestador (chat principal) actúa como ingeniero de software /
  arquitecto senior (sección "Rol del orquestador" en `CLAUDE.md`), y cada
  agente define su rol senior al inicio de su fichero
  (`.claude/agents/{developer,reviewer,security-auditor,quality-guardian}.md`).
  Se crean `reviewer` y `quality-guardian` como agentes de proyecto.
- Modelos sin cambios (perfil ahorro del usuario): developer sonnet (opus en
  seguridad), reviewer haiku, security-auditor sonnet (opus en seguridad),
  quality-guardian haiku. El rol senior es instrucción; la profundidad real
  también depende del modelo: subirlo solo si el usuario lo pide.
