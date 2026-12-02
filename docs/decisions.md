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
