# A6.1 Herencia de tablas

!!! info "Para quién es esto"
    Es material **avanzado y de un solo motor**. Da por sabida la [1.4 Jerarquías y casos especiales](../../u01/04-jerarquias.md): esta página hace **lo mismo que ahí**, pero con una sintaxis que PostgreSQL trae de serie en vez de escribirlo tú con `JOIN`.

## La idea, en una frase

En [1.4](../../u01/04-jerarquias.md) viste que «un gerente **es un** empleado» se resuelve con una tabla `empleados` y otra tabla `gerentes` enlazada por la misma clave, y que para ver **todos** los empleados (sean gerentes o no) hace falta un `LEFT JOIN`. PostgreSQL deja decir directamente **«la tabla `gerentes` hereda de `empleados`»**, con `INHERITS`, y entonces consultar la tabla general **ya incluye sola** las filas de sus hijas, sin que tengas que escribir el `JOIN`.

## Crear la jerarquía

```sql
CREATE TABLE vehiculos (
  id     INTEGER PRIMARY KEY,
  marca  TEXT NOT NULL,
  modelo TEXT NOT NULL
);
CREATE TABLE coches (
  puertas INTEGER NOT NULL
) INHERITS (vehiculos);
CREATE TABLE motos (
  cilindrada INTEGER NOT NULL
) INHERITS (vehiculos);

INSERT INTO coches VALUES (1, 'Seat', 'Ibiza', 5);
INSERT INTO motos  VALUES (2, 'Honda', 'CB500', 500);

SELECT * FROM vehiculos ORDER BY id;
```

Resultado:

| id | marca | modelo |
|---|---|---|
| 1 | Seat | Ibiza |
| 2 | Honda | CB500 |

*2 filas*

`coches` y `motos` **no repiten** las columnas `id`, `marca` y `modelo`: las heredan de `vehiculos`, y además añaden las suyas propias (`puertas`, `cilindrada`). Al consultar `vehiculos`, salen las dos filas **automáticamente** — aunque `vehiculos` en sí misma está vacía: las filas viven en las tablas hijas. Compáralo con el `LEFT JOIN` que tuviste que escribir a mano en [1.4](../../u01/04-jerarquias.md): aquí no hace falta.

## Una tabla hija tiene todas sus columnas, las heredadas y las propias

```sql
CREATE TABLE vehiculos (id INTEGER PRIMARY KEY, marca TEXT NOT NULL, modelo TEXT NOT NULL);
CREATE TABLE coches (puertas INTEGER NOT NULL) INHERITS (vehiculos);
INSERT INTO coches VALUES (1, 'Seat', 'Ibiza', 5);

SELECT * FROM coches;
```

Resultado:

| id | marca | modelo | puertas |
|---|---|---|---|
| 1 | Seat | Ibiza | 5 |

*1 fila*

## ONLY: preguntar solo por el padre, sin sus hijas

Si de verdad quieres **solo** las filas que están directamente en `vehiculos` (sin las de sus tablas hijas), se usa `ONLY`:

```sql
CREATE TABLE vehiculos (id INTEGER PRIMARY KEY, marca TEXT NOT NULL, modelo TEXT NOT NULL);
CREATE TABLE coches (puertas INTEGER NOT NULL) INHERITS (vehiculos);
INSERT INTO coches VALUES (1, 'Seat', 'Ibiza', 5);

SELECT * FROM ONLY vehiculos;
```

Resultado:

| id | marca | modelo |
|---|---|---|

*0 filas*

Cero filas: como se vio arriba, las filas viven **en las tablas hijas**, nunca en la tabla general (salvo que insertes directamente en ella, cosa que también se puede hacer, para un vehículo que no sea ni coche ni moto).

## La trampa: una PRIMARY KEY del padre no protege entre hijas

Esto es importante y sorprende a quien empieza: declarar `id` como clave primaria **en `vehiculos`** solo impide los duplicados **dentro de cada tabla hija por separado**, no entre unas hijas y otras. Dos vehículos con el mismo `id`, uno en `coches` y otro en `motos`, **se aceptan los dos**:

```sql
CREATE TABLE vehiculos (id INTEGER PRIMARY KEY, marca TEXT NOT NULL, modelo TEXT NOT NULL);
CREATE TABLE coches (puertas INTEGER NOT NULL) INHERITS (vehiculos);
CREATE TABLE motos (cilindrada INTEGER NOT NULL) INHERITS (vehiculos);

INSERT INTO coches VALUES (1, 'Seat', 'Ibiza', 5);
INSERT INTO motos  VALUES (1, 'Honda', 'CB500', 500);   -- mismo id, y NO falla

SELECT id, marca FROM vehiculos ORDER BY id;
```

Resultado:

| id | marca |
|---|---|
| 1 | Seat |
| 1 | Honda |

*2 filas*

Las dos filas tienen `id = 1`. Si tu aplicación necesita que el `id` sea único **en toda la jerarquía**, hay que conseguirlo de otra forma (una secuencia compartida que uses tú mismo al insertar, o directamente el patrón de [1.4](../../u01/04-jerarquias.md) con `JOIN`, donde la clave primaria real está en una sola tabla). `INHERITS` comparte **estructura y consultas**, no restricciones entre hermanas.

## ¿Cuándo usarlo?

`INHERITS` es poco frecuente en el día a día: la mayoría de proyectos prefieren el patrón portable de [1.4](../../u01/04-jerarquias.md), que funciona igual en cualquier motor y no tiene la trampa de arriba. Donde sí se usa de verdad es para **particionar** una tabla muy grande en trozos más manejables (por ejemplo, una tabla de ventas dividida en una tabla hija por año) — un uso de infraestructura, no de modelado de negocio.

## Errores frecuentes

| Error | Cómo evitarlo |
|---|---|
| Esperar que esto funcione igual en MySQL o SQL Server | `INHERITS` es de PostgreSQL; en otro motor, usa el patrón de [1.4](../../u01/04-jerarquias.md) |
| Dar por hecho que el `id` es único en toda la jerarquía | No lo es: cada tabla hija enforcia la suya por separado |
| Pensar que `vehiculos` guarda copias de las filas | No guarda nada: las filas están en las hijas; `vehiculos` solo las reúne al consultar |
| Usarlo para un ISA de negocio normal | Para eso, el patrón de [1.4](../../u01/04-jerarquias.md) es más seguro y portable |

## Para practicar

El ejercicio SA6.1 de [SA6 · Ejercicios](ejercicios.md) practica la herencia de tablas.
