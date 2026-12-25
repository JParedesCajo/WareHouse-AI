# Arquitectura
Next.js/TypeScript, Tailwind, shadcn/ui, Konva y Recharts; FastAPI/Pydantic, SQLAlchemy/Alembic; PostgreSQL; NetworkX y OR-Tools. PWA integrada en web. Monolito modular con motor Python puro.
```mermaid
flowchart LR
 U[Supervisor y operario] --> W[Web/PWA]
 W --> A[FastAPI]
 A --> D[(PostgreSQL)]
 A --> E[Motor de rutas]
 A --> I[Importación CSV/XLSX]
```
API REST versionada /api/v1, OpenAPI como contrato. Separar dominio, servicios, persistencia y adaptadores. Trabajos largos con tabla de jobs y worker local; estados queued/running/succeeded/failed, timeout y reintentos acotados. No bloquear petición HTTP. Estructura apps/web, apps/api, packages/optimization, database, tests, infrastructure, docs. No crear microservicios.
