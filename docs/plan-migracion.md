# Plan de migración (DEV-2042)

Migración **incremental**: no se reescribe todo de una vez. Cada paso deja el
proyecto compilando y la pantalla funcionando. Con los pasos 1–5 ya se migran
**Pedidos** y **Rondas**.

## Orden recomendado

### 1. `ui/Button` + presets de botones
- [ ] `components/ui/button/Button.tsx` (+ `button.styles.ts`, `index.ts`)
      con `variant`, `size`, `leftIcon`, `loading`, `disabled`, focus/a11y.
- [ ] `components/presets/buttons/NewButton.tsx`
- [ ] `components/presets/buttons/ExportButton.tsx`
- [ ] `components/presets/buttons/FiltersButton.tsx` (con `activeCount`)
- [ ] Reemplazar los botones duplicados de las vistas por estos presets.

### 2. `ui/PageHeader` + `ui/Toolbar`
- [ ] `components/ui/page-header/PageHeader.tsx` — recibe `title`, `actions:
      ReactNode`, `filters: ReactNode`.
- [ ] `components/ui/toolbar/Toolbar.tsx`.
- [ ] Crear `features/pedidos/components/PedidosHeader.tsx` usando `PageHeader` +
      presets.

### 3. `ui/StatusBadge` + preset `OrderStatusBadge` (mata el switch gigante)
- [ ] `components/ui/badge/StatusBadge.tsx` — pinta por `tone`.
- [ ] `features/pedidos/services/status.ts` — `normalizeOrderStatus`,
      `orderStatusToTone`, `orderStatusLabel`.
- [ ] `components/presets/status/OrderStatusBadge.tsx`.
- [ ] Reemplazar el switch/`getStatusVariant` en la tabla por
      `<OrderStatusBadge status={p.estado} />`.

### 4. `ui/Pagination`
- [ ] `components/ui/pagination/Pagination.tsx` + `usePaginationRange.ts`.
- [ ] La vista solo pasa `page`, `pageSize`, `total`, `onPageChange`.

### 5. `ui/Tabs`
- [ ] `components/ui/tabs/Tabs.tsx` — `items=[{id,label,icon,badgeCount}]`,
      `activeId`, `onChange`.
- [ ] El feature decide los items por pantalla de detalle.

## Después: vaciar las vistas

Por cada vista (`ListadoPedidosView`, `ListadoRondasView`, …):
- [ ] Mover `getColumns` → `components/columns/<modulo>.columns.tsx`.
- [ ] Mover `exportToCsv` → `services/export<Modulo>Csv.ts`.
- [ ] Mover fetch + carga de options + selección → `hooks/use<Modulo>ListController.ts`.
- [ ] Dejar la vista solo componiendo Header + Tabla + Paginación + Modal.

## Cómo pedírselo al agente

Un paso por mensaje, por ejemplo:

> "Haz el paso 1: crea `ui/Button` y los presets `NewButton`, `ExportButton`,
> `FiltersButton`, y reemplaza los botones duplicados de `ListadoPedidosView`."

> "Haz el paso 3 en Pedidos: extrae el switch de estados a `services/status.ts`
> y reemplázalo en la tabla por `OrderStatusBadge`."
