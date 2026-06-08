# Arquitectura: ui / presets / features

Por qué 3 niveles y qué vive en cada uno. (Referencia humana; las reglas que el
agente aplica están en `.claude/skills/frontend-refactor/SKILL.md`.)

## Nivel 1 — `ui/` (piezas base, 100% reutilizables)

Componentes "átomos" y "moléculas" que solo saben:
- cómo se ven (estilos),
- cómo se comportan en UI (disabled, loading, focus, accesibilidad),
- cómo aceptan props genéricas.

**No saben** nada de "Pedidos", "Rondas", "Guardar", "Exportar", "Pendiente".

Ejemplos: `Button` (`variant`, `size`, `leftIcon`), `Tabs` (renderiza items y
cambia tab), `Pagination` (rango con "…" y cambios de página), `StatusBadge`
(chip con un `tone`).

**Por qué es clave:** si mañana cambias el diseño (colores, padding, radius), lo
haces una sola vez.

## Nivel 2 — `presets/` (estándares del producto)

Componentes "semánticos de UI": acciones comunes del sistema con look consistente.

- `NewButton` = botón verde + icono plus + "Nuevo".
- `ExportButton` = botón azul + icono export + "Exportar".
- `SaveButton`, `ApplyButton`, `CancelButton`, …
- `OrderStatusBadge` = recibe el string de estado y lo traduce a `tone` + label.

**No hacen:** API, fetch, decidir qué exportar, crear pedidos. Eso lo decide la
vista/feature.

**Por qué es clave:** evita que en 10 pantallas se reescriba el mismo botón con
clases distintas. El equipo usa siempre lo mismo.

## Nivel 3 — `features/` (negocio y composición por módulo)

Todo lo específico del dominio:
- **Pedidos:** cómo se exportan, qué estados existen, filtros, columnas, modal de
  acciones masivas.
- **Rondas (picking):** estados de ronda, export, filtros, columnas.

Aquí vive:
- `services/` — reglas, mappers, export.
- `hooks/` — orquestación de estado, fetch, refetch, selección.
- `components/` — composición de UI para esa feature.

**Por qué es clave:** mantienes el código "en su lugar" y no mezclas UI con
negocio.

## En la práctica

`ListadoPedidosView.tsx` queda "tonto" y solo compone:

```
<PedidosHeader />
<PedidosTable />
<Pagination />
<BulkActionsModal />
```

No debería tener: `getColumns`, `getStatusVariant`, `exportToCsv` con
headers/rows, 3 `useEffect` de carga de options, ni lógica de selección mezclada
con UI. Todo eso se va a `hooks/` y `services/`.

`PedidosHeader` usa `PageHeader` (ui) + presets:
- `PageHeader` (UI) = layout genérico, recibe `ReactNode`.
- `PedidosHeader` (feature) = decide qué filtros y acciones mostrar.
- `NewButton` / `ExportButton` / `FiltersButton` (presets) = look estándar.

## Beneficios concretos

1. Consistencia visual real (igual, no "parecido").
2. Menos código duplicado.
3. Menos bugs por cambios laterales.
4. Refactor más fácil (cada cosa en su lugar).
5. Más velocidad: el equipo no inventa patrones en cada vista.
