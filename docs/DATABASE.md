# Modelo de datos preliminar
Todas las entidades empresariales llevan tenant_id; claves y referencias compuestas impiden relaciones cruzadas. UUID, timestamps UTC, unidades explícitas.
| Entidad | Campos principales |
|---|---|
| tenants/users/memberships | id, email, role, tenant_id |
| warehouses/layout_versions | id, warehouse_id, version, status |
| nodes/edges | layout_id, x_m, y_m, from_id, to_id, distance_m, enabled |
| locations | warehouse_id, code, node_id, level |
| products/product_locations | sku, barcode, location_id, external_ref |
| orders/order_lines | external_id, priority, status, sku, requested_qty |
| tasks/routes/route_steps | order_id, worker_id, layout_version, sequence, distance_m |
| pick_events/incidents | task_id, event_uuid, qty, location, timestamp, reason |
| import_batches/jobs/audit_events | status, hash, actor, error, timestamps |
Unique tenant+warehouse+code; tenant+source+external_id; event_uuid por tenant. Cantidades no negativas; confirmaciones transaccionales. Migraciones Alembic y rollback probado. Inventario importado es referencia, no libro oficial. RLS como defensa adicional con rol no propietario y contexto por transacción; probar también acceso de workers.
