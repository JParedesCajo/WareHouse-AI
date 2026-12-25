# Flujo operativo
Alta: TI autoriza instalación; administrador mide plano, registra nodos, pasillos y ubicaciones; supervisor valida recorrido físico y publica mapa. Importa catálogo y pedidos; corrige errores.
```mermaid
flowchart TD
 A[ERP/WMS exporta pedidos] --> B[Validar SKU y ubicaciones]
 B --> C{Datos válidos?}
 C -- No --> D[Corregir importación]
 D --> B
 C -- Sí --> E[Calcular ruta]
 E --> F[Supervisor asigna]
 F --> G[Operario confirma picking]
 G --> H{Incidencia?}
 H -- Sí --> I[Supervisor resuelve o replantea]
 I --> G
 H -- No --> J[Consolidar y verificar]
 J --> K[Exportar resultados y medir]
```
Ejemplo: PED-001, SKU aceite, 12 unidades, A03-R08-N02-P04. Operario confirma ubicación y producto; registra cantidad; supervisor resuelve faltantes. Sin red: cola local de eventos, indicador pendiente, reconciliación al volver. No declarar despacho oficial hasta confirmación externa.
