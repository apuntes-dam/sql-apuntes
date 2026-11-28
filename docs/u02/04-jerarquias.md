# 2.4 Jerarquías y casos especiales

Las dos páginas anteriores cubren el caso normal: entidades, relaciones 1:1/1:N/N:M y sus tablas. Hay tres situaciones algo más especiales que aparecen a menudo y conviene saber nombrar.

## Generalización y especialización: cuando una entidad es «un tipo de» otra

A veces unas entidades **comparten datos** pero cada una tiene también **los suyos propios**. En una empresa, todos los `empleados` tienen nombre y fecha de alta; pero un **gerente** tiene además un presupuesto que gestiona, y un **comercial** una comisión por venta. Decir «un gerente **es un** empleado» (y lo mismo un comercial) es una **generalización/especialización**, también llamada **ISA** (*is a*, «es un»).

Hay dos formas de llevarlo a tablas:

### Una tabla por cada subtipo (la más flexible)

La entidad general tiene su tabla; cada subtipo tiene **otra tabla aparte**, con la **misma clave primaria** que además es **clave foránea** hacia la tabla general. Así, cada fila del subtipo *es* una fila concreta de la general, nunca otra:

```sql
CREATE TABLE empleados (
  id     INTEGER PRIMARY KEY,
  nombre TEXT NOT NULL
);
CREATE TABLE gerentes (
  id          INTEGER PRIMARY KEY REFERENCES empleados(id),
  presupuesto REAL NOT NULL
);
CREATE TABLE comerciales (
  id       INTEGER PRIMARY KEY REFERENCES empleados(id),
  comision REAL NOT NULL
);
INSERT INTO empleados VALUES (1, 'Ana'), (2, 'Luis'), (3, 'Marta');
INSERT INTO gerentes VALUES (1, 50000);
INSERT INTO comerciales VALUES (2, 0.05), (3, 0.08);

SELECT e.nombre, g.presupuesto, c.comision
FROM empleados e
LEFT JOIN gerentes g ON g.id = e.id
LEFT JOIN comerciales c ON c.id = e.id
ORDER BY e.id;
```

Resultado:

| nombre | presupuesto | comision |
|---|---|---|
| Ana | 50000.0 | NULL |
| Luis | NULL | 0.05 |
| Marta | NULL | 0.08 |

*3 filas*

Ana es gerente (tiene fila en `gerentes`, no en `comerciales`); Luis y Marta son comerciales. Nada impide que alguien no sea ninguna de las dos cosas, ni (si tu negocio lo permitiera) que fuera las dos a la vez: cada subtipo se controla por separado.

!!! info "Esto es justo lo que PostgreSQL llama «herencia de tablas»"
    Algunos motores, como PostgreSQL, tienen una sintaxis propia para este mismo patrón (`CREATE TABLE gerentes (...) INHERITS (empleados)`), que además deja consultar «todos los empleados, sean del subtipo que sean» sin escribir el `LEFT JOIN` a mano. Se ve en el [A6.1](../avanzado/a6/01-herencia.md) del material avanzado — con sus propias ventajas y sus propias trampas.

### Una sola tabla con columna discriminadora (más simple, con columnas que no siempre se usan)

La alternativa es **una sola tabla** con una columna que diga **de qué subtipo es** cada fila, y columnas para los datos de cada subtipo que quedan vacías (`NULL`) cuando no aplican:

```sql
CREATE TABLE empleados (
  id          INTEGER PRIMARY KEY,
  nombre      TEXT NOT NULL,
  tipo        TEXT NOT NULL CHECK (tipo IN ('gerente', 'comercial')),
  presupuesto REAL,
  comision    REAL
);
INSERT INTO empleados VALUES
  (1, 'Ana', 'gerente', 50000, NULL),
  (2, 'Luis', 'comercial', NULL, 0.05);

SELECT nombre, tipo, presupuesto, comision FROM empleados ORDER BY id;
```

Resultado:

| nombre | tipo | presupuesto | comision |
|---|---|---|---|
| Ana | gerente | 50000.0 | NULL |
| Luis | comercial | NULL | 0.05 |

*2 filas*

Más sencilla de consultar (una sola tabla, sin `JOIN`), pero con dos inconvenientes: si hay muchos subtipos con muchas columnas propias, la tabla se llena de `NULL`; y nada impide, salvo el `CHECK`, que un «gerente» tenga rellena la `comision`. Con pocos subtipos y pocas columnas propias, suele ser la opción más práctica; con subtipos muy distintos entre sí, mejor una tabla por cada uno.

## Entidades débiles: lo que no puede existir sin su «dueño»

Una **entidad débil** es la que **no tiene sentido por sí sola**, ni identificador propio: solo existe «colgada» de otra entidad (la **fuerte**), y su clave se forma añadiendo algo a la clave de esa entidad. Ya usaste este patrón, sin el nombre, en [2.2](02-del-modelo-a-tablas.md): una **línea de pedido** no existe sin su pedido, y su clave es **la pareja** `(id_pedido, id_producto)`.

Otro ejemplo típico: las **líneas de una factura**. Una línea no tiene un número que la identifique por sí sola de forma global, solo «dentro de su factura»:

```sql
CREATE TABLE facturas (
  id    INTEGER PRIMARY KEY,
  fecha TEXT NOT NULL
);
CREATE TABLE lineas_factura (
  id_factura    INTEGER NOT NULL REFERENCES facturas(id),
  numero_linea  INTEGER NOT NULL,
  producto      TEXT    NOT NULL,
  cantidad      INTEGER NOT NULL,
  PRIMARY KEY (id_factura, numero_linea)
);
INSERT INTO facturas VALUES (1, '2026-03-01');
INSERT INTO lineas_factura VALUES (1, 1, 'Teclado', 2), (1, 2, 'Ratón', 1);

SELECT numero_linea, producto, cantidad FROM lineas_factura WHERE id_factura = 1 ORDER BY numero_linea;
```

Resultado:

| numero_linea | producto | cantidad |
|---|---|---|
| 1 | Teclado | 2 |
| 2 | Ratón | 1 |

*2 filas*

La señal para reconocer una entidad débil: si al borrar el «dueño» (la factura) **no tendría ningún sentido dejar huérfanas** sus líneas, y la clave de la entidad en cuestión **incluye la clave del dueño**, es una entidad débil.

## Interrelaciones con más de dos entidades, o con una entidad consigo misma

### N-aria: cuando participan tres o más entidades a la vez

Una relación no tiene por qué ser entre **dos** entidades. Una clínica donde «un médico **receta** un medicamento a un paciente, en una fecha»: el dato (qué medicamento, a quién, cuándo) depende **de los tres a la vez**, no de parejas sueltas. Se resuelve con una tabla que tiene **una clave foránea por cada entidad que participa**:

```sql
CREATE TABLE medicos (id INTEGER PRIMARY KEY, nombre TEXT NOT NULL);
CREATE TABLE pacientes (id INTEGER PRIMARY KEY, nombre TEXT NOT NULL);
CREATE TABLE medicamentos (id INTEGER PRIMARY KEY, nombre TEXT NOT NULL);
CREATE TABLE recetas (
  id_medico      INTEGER NOT NULL REFERENCES medicos(id),
  id_paciente    INTEGER NOT NULL REFERENCES pacientes(id),
  id_medicamento INTEGER NOT NULL REFERENCES medicamentos(id),
  fecha          TEXT NOT NULL,
  PRIMARY KEY (id_medico, id_paciente, id_medicamento, fecha)
);
INSERT INTO medicos VALUES (1, 'Dr. Ruiz');
INSERT INTO pacientes VALUES (1, 'Ana');
INSERT INTO medicamentos VALUES (1, 'Ibuprofeno'), (2, 'Paracetamol');
INSERT INTO recetas VALUES (1, 1, 1, '2026-01-10'), (1, 1, 2, '2026-01-10');

SELECT m.nombre AS medico, p.nombre AS paciente, med.nombre AS medicamento, r.fecha
FROM recetas r
JOIN medicos m ON m.id = r.id_medico
JOIN pacientes p ON p.id = r.id_paciente
JOIN medicamentos med ON med.id = r.id_medicamento
ORDER BY med.nombre;
```

Resultado:

| medico | paciente | medicamento | fecha |
|---|---|---|---|
| Dr. Ruiz | Ana | Ibuprofeno | 2026-01-10 |
| Dr. Ruiz | Ana | Paracetamol | 2026-01-10 |

*2 filas*

!!! warning "No se puede partir en tres relaciones binarias sueltas"
    Podría parecer que esto es lo mismo que «médico-paciente» + «médico-medicamento» + «paciente-medicamento» por separado, pero **no es verdad**: con tres tablas binarias sueltas se pierde **qué medicamento recetó qué médico a qué paciente en concreto**; solo quedaría «estos tres datos han coincidido alguna vez», no el hecho conjunto. Cuando el dato depende **de la combinación de los tres**, hace falta la tabla n-aria.

### Recursiva: cuando una entidad se relaciona consigo misma

Una relación también puede ser entre una entidad **y ella misma**: un empleado **tiene un jefe**, que también es un empleado. Se resuelve con una clave foránea que apunta **a la misma tabla**:

```sql
CREATE TABLE empleados (
  id      INTEGER PRIMARY KEY,
  nombre  TEXT NOT NULL,
  id_jefe INTEGER REFERENCES empleados(id)
);
INSERT INTO empleados VALUES
  (1, 'Elena (directora)', NULL),
  (2, 'Pablo', 1),
  (3, 'Nuria', 1),
  (4, 'Jorge', 2);

SELECT e.nombre, j.nombre AS jefe
FROM empleados e
LEFT JOIN empleados j ON j.id = e.id_jefe
ORDER BY e.id;
```

Resultado:

| nombre | jefe |
|---|---|
| Elena (directora) | NULL |
| Pablo | Elena (directora) |
| Nuria | Elena (directora) |
| Jorge | Pablo |

*4 filas*

Elena no tiene jefe (`id_jefe` es `NULL`): es la raíz de la jerarquía. Este `JOIN` solo enseña el jefe **directo** de cada uno; para recorrer **toda la cadena de mando** hacia arriba o hacia abajo (todos los que dependen de Elena, directa o indirectamente) hace falta una consulta recursiva, que es justo lo que enseña la [A2.1](../avanzado/a2/01-arboles.md) del material avanzado, con este mismo ejemplo.

## Errores frecuentes

| Error | Cómo evitarlo |
|---|---|
| Crear una tabla por subtipo cuando apenas hay columnas propias | Valora la columna discriminadora: es más simple |
| Permitir con un `CHECK` floja que un subtipo tenga datos de otro | Revisa qué columnas deberían ser `NOT NULL` según el `tipo` |
| Una entidad débil con clave propia, sin incluir la del dueño | Si no tiene sentido sin su dueño, la clave es **la pareja** |
| Descomponer una relación n-aria en varias binarias | Si el dato depende de la combinación de todas, hace falta una sola tabla con todas las claves foráneas |
| Olvidar que una clave foránea puede apuntar a su propia tabla | Es la forma normal de modelar una jerarquía (jefe, categoría padre, respuesta a un comentario...) |

## Para practicar

Los ejercicios S2.7 y S2.8 de [S2 · Ejercicios](ejercicios.md) practican estos tres casos.
