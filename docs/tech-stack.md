# Tech stack

Fuente: `docs/context.md` (respuestas 6-9) y `docs/decisions.md` ADR-001.
Versiones exactas: se fijan en el troceo que crea cada proyecto (no antes).

| Capa | Tecnología |
|------|-----------|
| Backend | Python 3.12+, FastAPI, Pydantic v2, SQLAlchemy 2 + Alembic, arquitectura hexagonal |
| Frontend | Vue 3 + TypeScript, Vite |
| Base de datos | PostgreSQL con Row-Level Security por tenant |
| Objetos | S3-compatible (MinIO on-prem), cifrado con clave por cliente |
| Cola | NATS JetStream o RabbitMQ (se decide en ADR al llegar a workers) |
| Identidad | Keycloak (OIDC, MFA, RBAC) |
| Secretos | HashiCorp Vault / KMS |
| IA | Puerto `LLMProvider`: Claude API o modelo local (vLLM) por cliente |
| Ejecución escaneos | Jobs K8s efímeros, gVisor / Kata-Firecracker, NetworkPolicy deny-all |
| Plataforma | Kubernetes + Helm, Terraform, Argo CD |
| Observabilidad | OpenTelemetry, Prometheus, Grafana, Loki |

## Comandos
(pendiente: se definen al crear los proyectos)
