# Avanzado

Material para ir más allá de las unidades 1 a 6. Cada unidad tiene su teoría, con ejemplos **ejecutados de verdad** sobre SQLite (salvo la A6, que se ejecuta sobre un PostgreSQL real: es la única cosa de esta sección que SQLite no puede hacer), y sus ejercicios con solución modelo bloqueada, igual que el resto de la web.

!!! info "Es un modo aparte"
    Esta sección solo aparece en el menú cuando activas el interruptor **Avanzado** de la cabecera. Así, quien está empezando no ve nada que no necesite todavía. Tu elección se guarda en el navegador.

| Unidad | Contenido |
|---|---|
| [A1 · Ventanas a fondo](a1/index.md) | Marcos de ventana, medias móviles, rankings, cuantiles y comparaciones con la fila anterior |
| [A2 · CTE recursivas y jerarquías](a2/index.md) | `WITH RECURSIVE`: árboles, grafos, ciclos y generación de series y calendarios |
| [A3 · Rendimiento y planes de ejecución](a3/index.md) | `EXPLAIN QUERY PLAN`, índices compuestos y de cobertura, consultas que no usan índice, estadísticas y paginación |
| [A4 · Concurrencia en la base de datos](a4/index.md) | Dos sesiones reales: aislamiento, bloqueos, actualizaciones perdidas, control optimista e interbloqueos |
| [A5 · SQL moderno](a5/index.md) | `UPSERT`, `RETURNING`, `INSERT ... SELECT`, JSON dentro de una columna y columnas generadas |
| [A6 · Un PostgreSQL real: herencia y arrays](a6/index.md) | Herencia de tablas (`INHERITS`) y columnas de tipo array, ejecutado sobre un PostgreSQL real |

!!! note "Antes de empezar"
    Da por sabidas las unidades 1 a 6 de la web, sobre todo la [U6 · SQL avanzado](../u06/index.md).
