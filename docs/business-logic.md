# Lógica de negocio

Fuente: `docs/context.md`. Solo lo confirmado por el usuario.

## Actores
- **Consultora** (operador de la plataforma): administra clientes y auditores.
- **Auditor**: ejecuta auditorías, valida hallazgos y propuestas de la IA, firma informes.
- **Cliente** (empresa auditada): ve sus informes y sube documentos/evidencias.
- Uso interno = consultora con un único cliente. Autoservicio = fase 2.

## Qué se audita
Aplicaciones de la empresa por tres vías: URL desplegada (dinámico), repositorio
(estático) y ejecutable (ingeniería inversa).

## Contra qué
- Seguridad: OWASP ASVS / Top 10 / MASVS, ENS, ISO 27001, NIS2, RGPD/LOPDGDD.
- Diseño de software: métricas de código, arquitectura y SOLID, dependencias y
  mantenimiento, revisión por IA tipo ingeniero senior.

## Reglas
- Controles organizativos: el cliente sube documentos, la IA propone cumplimiento
  y **el auditor humano valida**; la IA nunca decide sola.
- Proveedor de IA configurable por cliente (nube o local); consentimiento registrado.
- Entregables seleccionables por auditoría: dashboard, PDF firmado, matriz de
  cumplimiento, export técnico.
- Escaneo dinámico e ingeniería inversa requieren autorización expresa del cliente.
