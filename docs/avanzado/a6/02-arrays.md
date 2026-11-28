# A6.2 Columnas de tipo array

!!! info "Para quién es esto"
    Es material **avanzado y de un solo motor**. Da por sabida la [2.2 Del modelo a las tablas](../../u02/02-del-modelo-a-tablas.md), sobre todo la regla del **atributo multivaluado**.

## Lo que ya aprendiste, y la excepción de hoy

En [2.2](../../u02/02-del-modelo-a-tablas.md) aprendiste la regla: si un dato puede tener **varios valores a la vez** (los teléfonos de un cliente), se crea **una tabla aparte**, nunca una columna con varios valores metidos dentro. Esa regla sigue siendo la que debes aplicar **por defecto**. PostgreSQL, sin embargo, tiene un tipo de columna que **sí guarda una lista directamente**: el **array**. Existe porque a veces resulta más práctico, pero rompe a propósito esa regla (viola lo que en [2.3](../../u02/03-normalizacion.md) se llamaba la primera forma normal: una celda, un valor).

## Crear una columna array

Se declara con corchetes después del tipo (`TEXT[]`), y se rellena con `ARRAY[...]`:

```sql
CREATE TABLE productos (
  id        INTEGER PRIMARY KEY,
  nombre    TEXT NOT NULL,
  etiquetas TEXT[]
);

INSERT INTO productos VALUES
  (1, 'Camiseta', ARRAY['verano', 'algodón']),
  (2, 'Abrigo',   ARRAY['invierno', 'lana', 'oferta']),
  (3, 'Gorra',    NULL);

SELECT id, nombre, etiquetas FROM productos ORDER BY id;
```

Resultado:

| id | nombre | etiquetas |
|---|---|---|
| 1 | Camiseta | {verano, algodón} |
| 2 | Abrigo | {invierno, lana, oferta} |
| 3 | Gorra | NULL |

*3 filas*

PostgreSQL muestra el array entre llaves (`{verano, algodón}`). Un producto puede no tener ninguna etiqueta (`NULL`), tener una o tener varias: todo en **una sola columna**, sin tabla aparte.

## Buscar dentro del array: ANY

Para saber si un valor **está entre** los de la lista se usa `ANY`:

```sql
CREATE TABLE productos (id INTEGER PRIMARY KEY, nombre TEXT NOT NULL, etiquetas TEXT[]);
INSERT INTO productos VALUES
  (1, 'Camiseta', ARRAY['verano', 'algodón']),
  (2, 'Abrigo',   ARRAY['invierno', 'lana', 'oferta']);

SELECT nombre FROM productos WHERE 'oferta' = ANY(etiquetas);
```

Resultado:

| nombre |
|---|
| Abrigo |

*1 fila*

## Un elemento por su posición

Los arrays de PostgreSQL empiezan a contar en **el 1**, no en el 0 (al revés que la mayoría de lenguajes de programación — un detalle que confunde a quien viene de Java, Kotlin o Python):

```sql
CREATE TABLE productos (id INTEGER PRIMARY KEY, nombre TEXT NOT NULL, etiquetas TEXT[]);
INSERT INTO productos VALUES
  (1, 'Camiseta', ARRAY['verano', 'algodón']),
  (2, 'Abrigo',   ARRAY['invierno', 'lana', 'oferta']);

SELECT nombre, etiquetas[1] AS primera_etiqueta FROM productos ORDER BY id;
```

Resultado:

| nombre | primera_etiqueta |
|---|---|
| Camiseta | verano |
| Abrigo | invierno |

*2 filas*

## Convertir el array en filas: UNNEST

Si al final necesitas tratar cada elemento **como una fila** (por ejemplo, para contar cuántas veces aparece cada etiqueta), `unnest()` lo despliega — es la misma idea que `json_each` en la [A5.2](../a5/02-json.md), pero para arrays:

```sql
CREATE TABLE productos (id INTEGER PRIMARY KEY, nombre TEXT NOT NULL, etiquetas TEXT[]);
INSERT INTO productos VALUES
  (1, 'Camiseta', ARRAY['verano', 'algodón']),
  (2, 'Abrigo',   ARRAY['invierno', 'lana', 'oferta']);

SELECT nombre, unnest(etiquetas) AS etiqueta FROM productos ORDER BY id;
```

Resultado:

| nombre | etiqueta |
|---|---|
| Camiseta | verano |
| Camiseta | algodón |
| Abrigo | invierno |
| Abrigo | lana |
| Abrigo | oferta |

*5 filas*

Una vez desplegado en filas, se puede agrupar y contar con `GROUP BY` como cualquier otra consulta.

## ¿Cuándo sí y cuándo no?

| Usa una **tabla aparte** (la regla de 2.2) cuando... | Usa un **array** cuando... |
|---|---|
| Vas a buscar, filtrar o unir por esos valores a menudo | Es una lista corta que casi siempre lees y escribes **entera**, junto con el resto de la fila |
| Cada valor necesita sus propios datos (fecha, cantidad...) | Cada valor es **solo un dato simple** (una etiqueta, una palabra clave) |
| Quieres que la base de datos garantice que no se repite o que existe en otra tabla | No necesitas esas garantías para esta lista en concreto |

El array es una **excepción práctica**, no la forma por defecto de guardar una lista: si dudas, la tabla aparte casi siempre es la opción más segura y más portable.

## Errores frecuentes

| Error | Cómo evitarlo |
|---|---|
| Buscar un valor con `etiquetas = 'oferta'` en vez de `ANY` | Un array no es un texto: usa `'valor' = ANY(columna)` |
| Suponer que el primer elemento es `etiquetas[0]` | En PostgreSQL los arrays empiezan en **1** |
| Usar arrays para algo que luego necesitas consultar o unir a menudo | Esa necesidad es la señal de que tocaba una tabla aparte |
| Dar por hecho que esto funciona igual en otro motor | Es de PostgreSQL; MySQL y SQLite no tienen este tipo de columna |

## Para practicar

El ejercicio SA6.2 de [SA6 · Ejercicios](ejercicios.md) practica las columnas array.
