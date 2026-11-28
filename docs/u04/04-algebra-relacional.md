# 4.4 Álgebra relacional: la notación formal

Ya sabes hacer todo lo de esta página: es SQL que ya conoces. Lo que aprendes aquí es **otra forma de escribirlo**, con símbolos matemáticos en vez de palabras. Sirve para dos cosas: entender **qué hace realmente** una consulta por dentro, y no quedarte en blanco si algún día ves un enunciado o un libro que use esta notación en vez de SQL.

## Por qué existe esta notación

El **álgebra relacional** es anterior al propio SQL: es la teoría matemática de 1970 sobre la que se construyó. Cada operación toma una o dos tablas (técnicamente, **relaciones**) y devuelve **otra tabla**. Eso es importante: como el resultado siempre es una tabla, las operaciones se pueden **encadenar**, igual que anidas consultas en SQL.

## Las operaciones, una a una

| Símbolo | Nombre | Qué hace | En SQL ya lo escribes así |
|---|---|---|---|
| **σ** (sigma) | **Selección** | Se queda con **las filas** que cumplen una condición | `WHERE` |
| **π** (pi) | **Proyección** | Se queda con **las columnas** indicadas | La lista del `SELECT` |
| **⋈** | **Join** (unión natural) | Junta dos tablas por una columna en común | `JOIN ... ON` |
| **×** | **Producto cartesiano** | Combina **todas las filas de una con todas las de la otra** | `FROM a, b` sin condición |
| **∪** | **Unión** | Junta las filas de dos consultas (sin repetir) | `UNION` |
| **∩** | **Intersección** | Solo las filas que están **en las dos** | `INTERSECT` |
| **−** | **Diferencia** | Las filas de una que **no están** en la otra | `EXCEPT` |

La notación se escribe con la operación **antes** de la tabla, y la condición como subíndice. Por ejemplo, «los alumnos de Sevilla» es σ (selección: filtra filas) sobre la tabla `alumnos`, con la condición `ciudad = 'Sevilla'` como subíndice:

**σ**<sub>ciudad = 'Sevilla'</sub>(alumnos)

```sql
SELECT * FROM alumnos WHERE ciudad = 'Sevilla';
```

Resultado:

| id | nombre | apellido | nacimiento | ciudad | id_grupo |
|---|---|---|---|---|---|
| 2 | Luis | Romero | 2004-11-02 | Sevilla | 1 |
| 5 | Sara | Vega | 2005-09-09 | Sevilla | 2 |
| 10 | Dani | Soto | 2005-04-01 | Sevilla | 1 |
| 14 | Álex | Roca | 2004-03-03 | Sevilla | 2 |

*4 filas*

«Solo el nombre y el apellido de cada alumno» es una proyección (**π**, quédate con estas columnas) sobre `alumnos`:

**π**<sub>nombre, apellido</sub>(alumnos)

```sql
SELECT nombre, apellido FROM alumnos ORDER BY apellido;
```

Resultado:

| nombre | apellido |
|---|---|
| Raúl | Campos |
| Marta | Díaz |
| Ana | Gil |
| Irene | Lara |
| Elena | Marín |
| Pablo | Núñez |
| Lola | Ortiz |
| Marcos | Peña |
| Noa | Prieto |
| Álex | Roca |
| … | … |

*14 filas* (se muestran 10)

Las dos se combinan igual que combinas `WHERE` y el `SELECT` de columnas en la misma consulta: primero se filtran las filas (**σ**) y, sobre ese resultado, se escogen las columnas (**π**).

## El join, en realidad, es un producto cartesiano filtrado

Esta es la idea que más merece la pena entender: un `JOIN` **no es una operación mágica aparte**. Por dentro es un **producto cartesiano** (combina cada fila de una tabla con cada fila de la otra, sin ningún criterio) seguido de una **selección** que se queda solo con las combinaciones donde coincide la clave. En notación: **alumnos ⋈ grupos** es exactamente lo mismo que **σ**<sub>alumnos.id\_grupo = grupos.id</sub>(alumnos × grupos).

El producto cartesiano puro casi nunca es lo que quieres (con 14 alumnos y 3 grupos salen 42 combinaciones, la mayoría sin sentido):

```sql
SELECT COUNT(*) AS filas FROM alumnos, grupos;
```

Resultado:

| filas |
|---|
| 42 |

*1 fila*

Y con la condición de unión (lo que ya escribías en la [U4.1](01-join.md)) te quedas solo con las combinaciones correctas:

```sql
SELECT a.nombre, g.nombre AS grupo
FROM alumnos a, grupos g
WHERE a.id_grupo = g.id
ORDER BY a.apellido;
```

Resultado:

| nombre | grupo |
|---|---|
| Raúl | 2DAM-A |
| Marta | 1DAM-A |
| Ana | 1DAM-A |
| Elena | 2DAM-A |
| Pablo | 1DAM-B |
| Lola | 1DAM-B |
| Marcos | 2DAM-A |
| Noa | 2DAM-A |
| Álex | 1DAM-B |
| Luis | 1DAM-A |
| … | … |

*13 filas* (se muestran 10)

Esta última consulta y un `JOIN ... ON` escriben **exactamente la misma operación**; el `JOIN` solo es una forma más clara de leerla, que además evita olvidarse de la condición (sin ella, te comes el producto cartesiano entero, como en el primer ejemplo).

## Unión, intersección y diferencia

Estas tres son las que ya viste en [4.3](03-conjuntos.md), con los mismos requisitos (mismo número de columnas, y del mismo tipo): **∪** es `UNION`, **∩** es `INTERSECT` y **−** es `EXCEPT`.

## Tabla resumen

| Quiero... | Operación del álgebra | SQL |
|---|---|---|
| Filtrar filas | σ (selección) | `WHERE` |
| Elegir columnas | π (proyección) | Lista del `SELECT` |
| Combinar dos tablas por una clave | ⋈ (join) | `JOIN ... ON` |
| Todas las combinaciones, sin filtrar | × (producto cartesiano) | `FROM a, b` sin condición |
| Sumar los resultados de dos consultas | ∪ (unión) | `UNION` |
| Quedarme solo con lo que está en las dos | ∩ (intersección) | `INTERSECT` |
| Quitar de una lo que está en la otra | − (diferencia) | `EXCEPT` |

## Errores frecuentes

| Error | Cómo evitarlo |
|---|---|
| Pensar que es una sintaxis que hay que escribir | Es solo **otra forma de leer** el SQL que ya sabes |
| Confundir σ (filas) con π (columnas) | σ = `WHERE`; π = qué va en el `SELECT` |
| Creer que el `JOIN` es una operación nueva, distinta de todo lo demás | Es un producto cartesiano (×) con una selección (σ) encima |
| Escribir `FROM a, b` sin condición pensando que es un `JOIN` | Sin la condición es el producto cartesiano completo |

## Para practicar

El ejercicio S4.13 de [S4 · Ejercicios](ejercicios.md) pide traducir entre la notación y el SQL.
