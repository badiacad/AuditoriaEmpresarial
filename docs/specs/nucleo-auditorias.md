# Spec – Núcleo de auditorías

- Feature: nucleo-auditorias
- Estado: DRAFT
- Rama: `ccr-f7cc4407-zdueq5` (ramas por troceo tras aprobar roadmap)
- Depende de: ADR-001
- Fecha: 2026-12-02

## Contexto
La plataforma (ver `docs/context.md`, `docs/business-logic.md`) audita aplicaciones
de clientes de una consultora. Antes de cualquier escaneo hace falta el dominio
base: quién es el cliente, qué activos tiene, qué auditoría se hace, quién está
autorizado y con qué alcance firmado. Todo lo demás (escáneres, IA, informes)
cuelga de este núcleo.

## Objetivo
Backend FastAPI (hexagonal) que gestione, con aislamiento estricto por cliente:
1. **Tenants** (empresas cliente) y su configuración (proveedor IA nube/local,
   consentimiento de envío a nube, política de retención).
2. **Usuarios y roles** delegados en Keycloak (OIDC): `admin_consultora`,
   `auditor`, `cliente`. El backend solo valida tokens y aplica RBAC.
3. **Activos auditables** del cliente: `url`, `repositorio`, `binario`.
4. **Auditorías**: alcance (activos + marcos normativos + dimensiones de
   calidad), auditores asignados, entregables seleccionados, ciclo de estados.
5. **Autorización de alcance**: documento firmado por el cliente que habilita
   los análisis; sin autorización vigente **ninguna auditoría puede pasar a
   ejecución**.
6. **Registro de actividad inmutable** (append-only) de toda acción relevante.

## Modelo de dominio (propuesto)
```
Tenant 1─* Activo
Tenant 1─* Auditoria *─* Activo
Auditoria 1─* AutorizacionAlcance   (vigente = firmada, no caducada, no revocada)
Auditoria *─* Auditor (usuario)
Auditoria ── marcos: {OWASP_ASVS, OWASP_TOP10, OWASP_MASVS, ENS, ISO27001, NIS2, RGPD}
Auditoria ── dimensiones_calidad: {metricas, arquitectura, dependencias, revision_ia}
Auditoria ── entregables: {dashboard, pdf_firmado, matriz, export_tecnico}
EventoAuditoria (append-only): actor, tenant, acción, entidad, timestamp, hash encadenado
```

Estados de `Auditoria`:
`borrador → pendiente_autorizacion → autorizada → en_ejecucion → en_revision → cerrada`
(+ `cancelada` desde cualquier estado anterior a `cerrada`). Las transiciones
son reglas de dominio puras y testeadas.

## Alcance
- Proyecto backend (estructura hexagonal: `domain/`, `application/`,
  `adapters/` http, persistencia, identidad).
- Entidades, value objects y reglas de transición del dominio.
- Persistencia PostgreSQL + migraciones Alembic + **RLS por tenant**.
- API REST versionada (`/api/v1`) con OpenAPI para los CRUD y transiciones.
- Validación de JWT de Keycloak y RBAC por endpoint.
- Subida del documento de autorización a almacenamiento de objetos (adaptador
  S3) guardando hash SHA-256.
- Registro de actividad con hash encadenado (detección de manipulación).
- Tests: unitarios de dominio, integración con PostgreSQL real (Testcontainers),
  test de aislamiento entre tenants.

## No alcance
- Ejecución de escaneos, cola, workers, sandbox (feature `plataforma-ejecucion`).
- IA, catálogos de controles, informes (features posteriores).
- Frontend Vue (se aborda cuando exista API estable).
- Despliegue K8s/Helm (feature `despliegue`); aquí solo docker compose de desarrollo.
- Firma electrónica cualificada integrada (ver dudas).

## Ficheros (previstos)
- `backend/pyproject.toml`, `backend/src/auditoria/{domain,application,adapters}/…`
- `backend/migrations/` (Alembic)
- `backend/tests/{unit,integration}/`
- `compose.dev.yaml` (PostgreSQL, MinIO, Keycloak para desarrollo)

## Riesgos
- **Fuga entre tenants**: mitigado con RLS + tests de aislamiento obligatorios.
- **Escaneo sin permiso legal**: bloqueo duro en dominio sin autorización vigente.
- **Manipulación de registros**: append-only + hash encadenado.
- Complejidad de Keycloak en local: compose de desarrollo con realm preconfigurado.

## Dudas (de negocio, las resuelve el usuario)
1. ¿La autorización de alcance basta con un PDF subido y firmado fuera de la
   plataforma, o hay que integrar firma electrónica (p. ej. certificado
   FNMT / eIDAS) dentro de la app?
2. ¿Caduca la autorización? (p. ej. ventana de fechas en la que se permite escanear).
3. ¿El cliente puede tener varios usuarios con permisos distintos (p. ej.
   solo lectura vs. quien sube documentos), o un único rol `cliente` basta?
4. ¿Política de retención por defecto de código/binarios tras cerrar la auditoría?
