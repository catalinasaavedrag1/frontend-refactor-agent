# frontend-refactor-agent

Agente para limpiar y reestructurar código frontend hacia una arquitectura de
**3 niveles**: `ui/` (átomos reutilizables) → `presets/` (estándares del
producto) → `features/` (negocio por módulo).

Nace de la necesidad descrita en el issue **DEV-2042** ("Limpiar código front"):
botones, filtros, header, paginación y tablas se repiten en todas las páginas con
estilos distintos, y la lógica de negocio (export, filtros, estados) está mezclada
dentro de las vistas. Este agente migra ese código **de a poco**, sin reescribir
todo de una vez.

## Cómo está construido

No es un programa que ejecutas: son **definiciones que Claude Code carga**.

| Pieza | Archivo | Rol |
|-------|---------|-----|
| **Skill** | `.claude/skills/frontend-refactor/SKILL.md` | El "cerebro": las reglas de arquitectura y el orden de migración. |
| **Subagente** | `.claude/agents/frontend-refactor.md` | El "ejecutor": aplica el Skill sobre un componente/feature a la vez. |
| **Docs** | `docs/arquitectura.md`, `docs/plan-migracion.md` | Referencia humana de la arquitectura y el plan paso a paso. |

## Cómo usarlo

1. Copia la carpeta `.claude/` a la raíz de tu repo de frontend
   (por ejemplo `truck-workshop-frontend`):

   ```bash
   cp -r frontend-refactor-agent/.claude  /ruta/a/tu-frontend/
   ```

2. Abre Claude Code en ese repo y pídele un paso concreto, por ejemplo:

   - *"Crea el `Button` base en `ui/` y los presets `NewButton` y `ExportButton`."*
   - *"Migra `ListadoPedidosView` para que solo componga Header + Tabla + Paginación + Modal; mueve la lógica a hooks/ y services/."*
   - *"Reemplaza el switch gigante de estados por el patrón de 3 capas (status.ts → StatusBadge → OrderStatusBadge)."*

   El subagente `frontend-refactor` se activa con esas peticiones (o invócalo
   explícitamente), y sigue las reglas del Skill.

3. Revisa el diff y haz commit. El agente trabaja **incrementalmente**: un
   componente o una feature por vez, sin romper lo que ya funciona.

## Orden recomendado (de DEV-2042)

1. `ui/Button` + presets `NewButton` / `ExportButton` / `FiltersButton`
2. `ui/PageHeader` + `ui/Toolbar`
3. `ui/StatusBadge` + preset `OrderStatusBadge` (elimina el switch gigante)
4. `ui/Pagination`
5. `ui/Tabs`

Con eso ya se migran **Pedidos** y **Rondas** y el cambio se nota de inmediato.
Ver `docs/plan-migracion.md` para el detalle.
