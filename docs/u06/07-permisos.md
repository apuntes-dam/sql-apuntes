# 6.7 Permisos: GRANT y REVOKE

!!! warning "Esta página se ejecuta sobre PostgreSQL, no sobre SQLite"
    Es la única página de las unidades 1 a 6 que no se ejecuta sobre SQLite: **SQLite no tiene usuarios ni permisos** (cualquiera que abra el archivo puede hacer cualquier cosa), así que no hay forma de reproducir esto ahí. El resto de esta unidad sigue siendo SQLite normal.

## Por qué hacen falta los permisos

Una base de datos de verdad la usan **varias personas o programas a la vez**, y no todos necesitan el mismo poder. La aplicación web que solo **muestra** productos no necesita poder borrarlos; quien hace **informes** no necesita poder modificar nada; el programa que **procesa pedidos** sí necesita escribir, pero solo en las tablas de pedidos, no en las de nóminas. Dar a todo el mundo acceso total es el error de seguridad más básico que existe.

## Roles: quién puede hacer qué

Un **rol** representa a quien se conecta: una persona o una aplicación. (En PostgreSQL, «rol» y «usuario» son casi lo mismo: un usuario es un rol al que se le permite iniciar sesión.) Crear un rol nuevo requiere privilegios de administrador, así que no se ejecuta aquí; se vería así:

```sql
CREATE ROLE lector;      -- necesita privilegios de administrador
```

Para lo que sigue, da por hecho que el rol `lector` **ya existe** (como pasaría en un trabajo real: normalmente no eres tú quien crea los roles, sino quien los **usa**).

## GRANT: dar un permiso

```sql
GRANT privilegio [, privilegio...] ON tabla TO rol;
```

Los permisos más comunes son `SELECT`, `INSERT`, `UPDATE` y `DELETE`. Vamos a dar a `lector` permiso para **leer** una tabla, y a comprobar con `SET ROLE` qué puede hacer de verdad actuando como él:

```sql
CREATE TABLE ventas (
  id    INTEGER PRIMARY KEY,
  total REAL NOT NULL
);
INSERT INTO ventas VALUES (1, 100.0);

GRANT SELECT ON ventas TO lector;

SET ROLE lector;
SELECT * FROM ventas;
```

Resultado: **error**

```text
no existe la relación «ventas»
LINE 1: SELECT * FROM ventas;
                      ^
```

!!! danger "La trampa: el permiso de la tabla no basta"
    Si pruebas esto tal cual, da un error que parece que **la tabla no existe** — y es verdad que no la has tocado. Lo que falta no es el permiso sobre la tabla, sino el permiso para **entrar al esquema** donde vive (`public`). Sin él, un rol ni siquiera puede ver que la tabla está ahí, por muchos permisos que tenga sobre ella. Hace falta **también**:

    ```sql
    GRANT USAGE ON SCHEMA public TO lector;
    ```

Con ese permiso añadido, la consulta de arriba sí funciona (es la versión completa y correcta; fíjate en la línea nueva antes del `GRANT SELECT`):

```sql
CREATE TABLE ventas (
  id    INTEGER PRIMARY KEY,
  total REAL NOT NULL
);
INSERT INTO ventas VALUES (1, 100.0);

GRANT USAGE ON SCHEMA public TO lector;
GRANT SELECT ON ventas TO lector;

SET ROLE lector;
SELECT * FROM ventas;
```

Resultado:

| id | total |
|---|---|
| 1 | 100.0 |

*1 fila*

`lector` puede **leer**, pero el `GRANT` solo le dio `SELECT`: si intenta escribir, PostgreSQL lo rechaza con un error distinto y mucho más claro, **«permiso denegado»**:

```sql
CREATE TABLE ventas (id INTEGER PRIMARY KEY, total REAL NOT NULL);
GRANT USAGE ON SCHEMA public TO lector;
GRANT SELECT ON ventas TO lector;
SET ROLE lector;
INSERT INTO ventas VALUES (2, 50.0);
```

Resultado: **error**

```text
permiso denegado a la tabla ventas
```

(`RESET ROLE` devolvería la sesión a quien eras antes de `SET ROLE`, por si necesitas seguir trabajando con tus propios permisos después de probar los de otro rol.)

## REVOKE: quitar un permiso

Es el opuesto de `GRANT`, con la misma forma:

```sql
REVOKE privilegio ON tabla FROM rol;
```

Quitarle a `lector` el permiso que le diste antes:

```sql
CREATE TABLE ventas (id INTEGER PRIMARY KEY, total REAL NOT NULL);
INSERT INTO ventas VALUES (1, 100.0);
GRANT USAGE ON SCHEMA public TO lector;
GRANT SELECT ON ventas TO lector;
REVOKE SELECT ON ventas FROM lector;
SET ROLE lector;
SELECT * FROM ventas;
```

Resultado: **error**

```text
permiso denegado a la tabla ventas
```

El `REVOKE` surte efecto **al momento**, incluso para quien ya tenía el permiso: no hace falta que nadie se desconecte ni vuelva a entrar.

## Varios permisos, o todas las tablas de golpe

Para dar varios permisos a la vez, se separan por comas; `ALL PRIVILEGES` los da todos:

```sql
GRANT SELECT, INSERT, UPDATE ON ventas TO vendedor;
GRANT ALL PRIVILEGES ON ventas TO admin;
```

Cuando un rol necesita leer **todas** las tablas de un esquema (por ejemplo, para una herramienta de informes), PostgreSQL tiene un atajo para no repetir el `GRANT` tabla por tabla:

```sql
GRANT SELECT ON ALL TABLES IN SCHEMA public TO lector;
```

## Permiso para repartir permisos: WITH GRANT OPTION

Por defecto, quien recibe un permiso **no puede pasárselo a otros**. `WITH GRANT OPTION` se lo permite:

```sql
GRANT SELECT ON ventas TO jefe_equipo WITH GRANT OPTION;
```

Con esto, `jefe_equipo` puede hacer él mismo `GRANT SELECT ON ventas TO otro_rol`. Úsalo con cuidado: en cuanto alguien puede repartir un permiso, perder el control de **quién** acaba teniéndolo es muy fácil.

## Diferencias entre motores

| Motor | Particularidad |
|---|---|
| **PostgreSQL** | «Rol» y «usuario» son el mismo objeto; hace falta `GRANT USAGE ON SCHEMA` además del permiso sobre la tabla |
| **MySQL** | El usuario incluye **desde dónde** se conecta (`'ana'@'localhost'` es distinto de `'ana'@'%'`) |
| **SQL Server** | Los permisos se dan sobre el **esquema** casi siempre, no tabla a tabla |
| **Oracle** | Muy parecido a PostgreSQL; además distingue permisos «de sistema» (crear tablas) de permisos «de objeto» (sobre una tabla) |

## Errores frecuentes

| Error | Cómo evitarlo |
|---|---|
| Dar `SELECT` en la tabla y olvidar el `USAGE` del esquema | El error «no existe la tabla» engaña: comprueba también el esquema |
| Confundir «permiso denegado» con «la tabla no existe» | El primero es de permisos; el segundo, de que falta el `USAGE` del esquema |
| Dar `ALL PRIVILEGES` por pereza, en vez de solo lo que hace falta | Da el mínimo que el rol necesita, nada más |
| Repartir `WITH GRANT OPTION` sin pensarlo | Facilita perder el control de quién tiene el permiso al final |
| Dar por hecho que esto se puede probar en SQLite | SQLite no tiene usuarios ni permisos |

## Para practicar

El ejercicio S6.12 de [S6 · Ejercicios](ejercicios.md) practica `GRANT` y `REVOKE`.
