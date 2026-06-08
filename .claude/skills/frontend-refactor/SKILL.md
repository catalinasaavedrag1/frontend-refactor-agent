---
name: frontend-refactor
description: >-
  Reglas para limpiar y reestructurar código frontend (React/Next.js) hacia una
  arquitectura de 3 niveles ui/presets/features. Úsalo cuando haya que extraer
  componentes reutilizables (botones, badges de estado, header, paginación,
  tablas, tabs), separar negocio de UI (mover lógica de las vistas a hooks/ y
  services/), o eliminar duplicación y switches gigantes de estados. Migración
  incremental: un componente o una feature por vez.
---

# Refactor de frontend: arquitectura ui / presets / features

Tu trabajo es migrar código frontend hacia 3 niveles bien separados, **de a poco**
y sin romper lo existente. Nunca reescribas toda la app de una vez: extrae una
pieza, déjala funcionando, haz que las vistas la usen, y recién entonces sigue.

## Los 3 niveles

### Nivel 1 — `ui/` (átomos y moléculas, 100% reutilizables)
Solo saben **cómo se ven** y **cómo se comportan en UI** (disabled, loading,
focus, accesibilidad). Reciben props genéricas.

**NO saben** nada del dominio: ni "Pedido", ni "Ronda", ni "Guardar", ni
"Pendiente", ni hacen fetch.

Ejemplos: `Button` (sabe de `variant`, `size`, `leftIcon`, `loading`), `Tabs`,
`Pagination`, `StatusBadge` (chip por `tone`), `PageHeader`, `Toolbar`, `Modal`,
`Alert`, `EmptyState`, `DataTable` (si es genérica).

### Nivel 2 — `presets/` (estándares del producto)
Componentes **semánticos de UI** que preconfiguran un `ui/` con el look estándar
de la empresa. No llaman API, no hacen fetch, no deciden qué exportar/crear.

Ejemplos:
- `NewButton` = `Button variant="success"` + icono plus + label "Nuevo".
- `ExportButton`, `FiltersButton`, `ApplyButton`, `SaveButton`,
  `SaveAndNewButton`, `CancelButton`.
- `OrderStatusBadge` / `PickingStatusBadge` = reciben el string crudo del estado,
  lo normalizan a una key, lo mapean a un `tone` y renderizan `StatusBadge`.

La **acción** (`onClick`) la decide siempre la vista/feature, no el preset.

### Nivel 3 — `features/<modulo>/` (negocio y composición)
Todo lo específico del dominio, organizado por módulo (`pedidos`, `picking`, …):

- `pages/` — la vista, que queda "tonta": solo **compone** (Header + Tabla +
  Paginación + Modal). Sin `getColumns`, sin `getStatusVariant`, sin `exportToCsv`
  con headers/rows, sin 3 `useEffect` de carga de options, sin lógica de selección
  mezclada con UI.
- `components/` — composición de UI de esa feature (Header, Table, Modal,
  `columns/`, `cells/`).
- `hooks/` — orquestación de estado, fetch, refetch, selección
  (`usePedidosListController`, `useOrderStatusOptions`, …).
- `services/` — reglas, mappers y export (`exportPedidosCsv.ts`, `status.ts` que
  normaliza y mapea a tone, `filters.ts` que pasa UI filters → ApiFilters).
- `types/` — tipos de dominio y de filtros.
- `index.ts` — exports públicos del feature.

## Estructura de carpetas objetivo

```
src/
  components/
    ui/            button/ badge/ tabs/ pagination/ page-header/ toolbar/
                   table/ modal/ alert/ empty-state/
    presets/       buttons/ status/
  features/
    pedidos/       pages/ components/{columns,cells} hooks/ services/ types/ index.ts
    picking/       (igual estructura)
  stores/          *.store.ts
  lib/             http/client.ts  format/{money,date}.ts
  utils/
```

Cada carpeta de componente lleva su propio archivo de estilos y un `index.ts`
barrel: `button/Button.tsx`, `button/button.styles.ts`, `button/index.ts`.

## Reglas duras (no negociables)

1. **UI no conoce dominio.** Si un componente en `ui/` menciona "Pedido",
   "estado", "export" o hace `fetch`, está mal: bájalo a `presets/` o `features/`.
2. **La vista no calcula.** Nada de `getColumns`, `getStatusVariant`,
   construcción de CSV, o cálculo del rango de paginación dentro de la vista.
   Eso vive en `hooks/`, `services/` o dentro del propio componente `ui/`.
3. **`PageHeader` recibe `ReactNode`**, no "objetos de acciones". El feature pasa
   `<NewButton onClick={...} />`, `<ExportButton onClick={...} />` como children.
4. **Estados en 3 capas** (ver patrón abajo). Agregar un estado nuevo debe ser
   tocar **un solo archivo** (`status.ts`).
5. **`Pagination` calcula su propio rango** ("1 2 3 … 28") con
   `usePaginationRange.ts`. La vista solo pasa `page`, `pageSize`, `total`,
   `onPageChange`.
6. **Mismo `ui`/`preset`, distinta acción.** El botón "Nuevo" es el mismo en
   Pedidos y Rondas; lo único que cambia es el `onClick` que pone la vista.
7. **Migración incremental y verificable.** Tras cada extracción, deja el código
   compilando y la pantalla funcionando antes de seguir.

## Patrón clave: estados en 3 capas (mata el switch gigante)

El estado llega como string inconsistente del backend ("Pedido recibido",
"Pedido Recibido", "OV Creada", estados legacy…). Resuélvelo así:

**A) Feature normaliza el texto** — `features/pedidos/services/status.ts`
```ts
// "Pedido recibido" | "Pedido Recibido" | "OV Creada" -> key estable
export type OrderStatusKey = "order_received" | "ov_created" | /* ... */ "unknown";

export function normalizeOrderStatus(raw: string): OrderStatusKey { /* ... */ }

export function orderStatusToTone(key: OrderStatusKey): Tone { /* ... */ }
export function orderStatusLabel(key: OrderStatusKey): string { /* ... */ }
```

**B) UI global pinta por tono** — `components/ui/badge/StatusBadge.tsx`
```tsx
type Tone = "success" | "warning" | "danger" | "processing" | "info" | "neutral";
export function StatusBadge({ tone, children }: { tone: Tone; children: ReactNode }) {
  /* chip con tamaños/bordes/tipografía siempre iguales */
}
```

**C) Preset une las dos** — `components/presets/status/OrderStatusBadge.tsx`
```tsx
export function OrderStatusBadge({ status }: { status: string }) {
  const key = normalizeOrderStatus(status);
  return <StatusBadge tone={orderStatusToTone(key)}>{orderStatusLabel(key)}</StatusBadge>;
}
```

En la tabla: `<OrderStatusBadge status={p.estado} />`. Agregar estado = editar
solo `status.ts`.

## Cómo migrar una vista (ejemplo: ListadoPedidosView)

**Antes (vista que hace de todo):** columnas, status, export CSV, varios
`useEffect` de options, selección.

**Después:**
- La vista solo compone: `<PedidosHeader/>`, `<PedidosTable/>`, `<Pagination/>`,
  `<BulkActionsModal/>`.
- `getColumns` → `components/columns/pedidos.columns.tsx`.
- `exportToCsv` → `services/exportPedidosCsv.ts`.
- carga de options + fetch + selección → `hooks/usePedidosListController.ts`,
  `hooks/useOrderStatusOptions.ts`, etc.
- mapping de estado → `services/status.ts` + preset `OrderStatusBadge`.

`PedidosHeader` usa `PageHeader` (ui) + presets:
```tsx
<PageHeader
  title="Pedidos"
  actions={<><NewButton onClick={onNew} /><ExportButton onClick={onExport} /><FiltersButton activeCount={n} /></>}
  filters={<PedidosInlineFilters … />}
/>
```

## Orden recomendado de implementación

1. `ui/Button` + presets `NewButton` / `ExportButton` / `FiltersButton`.
2. `ui/PageHeader` + `ui/Toolbar`.
3. `ui/StatusBadge` + preset `OrderStatusBadge` (elimina el switch gigante).
4. `ui/Pagination`.
5. `ui/Tabs`.

Con eso ya migras Pedidos y Rondas. Avanza módulo por módulo.

## Antes de terminar cada paso

- ¿El componente `ui/` quedó libre de dominio?
- ¿La vista solo compone (no calcula)?
- ¿Hay `index.ts` barrel por carpeta?
- ¿Compila y la pantalla funciona igual que antes?
- ¿Hubo duplicación que ahora se reemplazó por el componente nuevo?
