# SA6 · Ejercicios de herencia y arrays

<div class="ej-gate" data-unit="a6" data-nombre="A6 · Un PostgreSQL real: herencia y arrays"></div>

Estos dos ejercicios se ejecutan sobre un **PostgreSQL real**, no sobre SQLite: incluye tú las sentencias de creación, igual que en los demás ejercicios.

## Ejercicio SA6.1

**Figuras geométricas.** Crea una tabla `figuras` (`id` clave primaria, `color`) y dos tablas que **hereden** de ella: `circulos` (añade `radio`) y `rectangulos` (añade `base` y `altura`). Inserta un círculo rojo (`id` 1, radio `3.0`) y un rectángulo azul (`id` 2, base `4.0`, altura `2.0`). Muestra `id` y `color` de **todas** las figuras, consultando solo la tabla `figuras`, ordenadas por `id`.

**Resultado esperado:**

| id | color |
|---|---|
| 1 | rojo |
| 2 | azul |

*2 filas*

<details class="sol" data-key="sql/a6/SA6.1">
<summary>Solución modelo (bloqueada)</summary>
<div class="sol-body"><p class="sol-aviso">🔒 La solución completa está bloqueada. Esto es solo un ejemplo de cómo empieza:</p><pre><code>CREATE TABLE figuras (
  id    INTEGER PRIMARY KEY,
  color TEXT NOT NULL
);
CREATE TABLE circulos (
-- ... (resto de la solución bloqueado)</code></pre></div>
</details>

## Ejercicio SA6.2

**Idiomas de los alumnos.** Crea una tabla `alumnos` (`id` clave primaria, `nombre`, `idiomas` de tipo array de texto). Inserta a Ana, que habla inglés y francés, y a Luis, que solo habla inglés. Muestra el `nombre` de quien hable **francés**.

**Resultado esperado:**

| nombre |
|---|
| Ana |

*1 fila*

<details class="sol" data-key="sql/a6/SA6.2">
<summary>Solución modelo (bloqueada)</summary>
<div class="sol-body"><p class="sol-aviso">🔒 La solución completa está bloqueada. Esto es solo un ejemplo de cómo empieza:</p><pre><code>CREATE TABLE alumnos (
  id      INTEGER PRIMARY KEY,
  nombre  TEXT NOT NULL,
  idiomas TEXT[]
);
-- ... (resto de la solución bloqueado)</code></pre></div>
</details>
