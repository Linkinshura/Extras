# Triggers (Disparadores) en SQL

## ¿Qué es un Trigger?

Un **Trigger** (o **Disparador**) es un bloque de código SQL que **se ejecuta automáticamente** cuando ocurre un determinado evento sobre una tabla.

Los triggers permiten automatizar tareas sin necesidad de que el usuario las ejecute manualmente.

---

# ¿Cuándo se ejecuta un Trigger?

Un trigger puede ejecutarse cuando ocurre alguna de estas operaciones:

- `INSERT` → Se inserta un nuevo registro.
- `UPDATE` → Se modifica un registro existente.
- `DELETE` → Se elimina un registro.

Además, puede ejecutarse:

- **BEFORE** → Antes de que ocurra la operación.
- **AFTER** → Después de que la operación se complete.

---

# Sintaxis

```sql
CREATE TRIGGER nombre_trigger
BEFORE | AFTER INSERT | UPDATE | DELETE
ON nombre_tabla
FOR EACH ROW
BEGIN
    -- Instrucciones SQL
END;
```

---

# BEFORE y AFTER

## BEFORE

El trigger se ejecuta **antes** de realizar la operación.

Se utiliza cuando se desea:

- Validar datos.
- Modificar valores antes de guardarlos.
- Evitar operaciones incorrectas.

Ejemplo:

```sql
BEFORE INSERT
```

---

## AFTER

El trigger se ejecuta **después** de que la operación se haya realizado correctamente.

Se utiliza para:

- Registrar cambios.
- Actualizar otras tablas.
- Guardar historiales.
- Enviar información a tablas de auditoría.

Ejemplo:

```sql
AFTER UPDATE
```

---

# Ejemplo 1: AFTER INSERT

Tabla de empleados:

```sql
CREATE TABLE Empleados (
    ID INT PRIMARY KEY,
    Nombre VARCHAR(50)
);
```

Tabla para registrar acciones:

```sql
CREATE TABLE Registro (
    Mensaje VARCHAR(100)
);
```

Creamos el trigger:

```sql
CREATE TRIGGER trg_nuevo_empleado
AFTER INSERT
ON Empleados
FOR EACH ROW
BEGIN
    INSERT INTO Registro
    VALUES ('Se agregó un nuevo empleado.');
END;
```

Ahora:

```sql
INSERT INTO Empleados
VALUES (1,'Juan');
```

Automáticamente se ejecutará:

```sql
INSERT INTO Registro
VALUES ('Se agregó un nuevo empleado.');
```

---

# Ejemplo 2: BEFORE INSERT

Supongamos que ningún salario puede ser negativo.

```sql
CREATE TABLE Empleados (
    ID INT,
    Nombre VARCHAR(50),
    Salario DECIMAL(10,2)
);
```

Creamos el trigger:

```sql
CREATE TRIGGER trg_validar_salario
BEFORE INSERT
ON Empleados
FOR EACH ROW
BEGIN
    IF NEW.Salario < 0 THEN
        SET NEW.Salario = 0;
    END IF;
END;
```

Si intentamos insertar:

```sql
INSERT INTO Empleados
VALUES (1,'Ana',-500);
```

El salario almacenado será:

```text
0
```

---

# OLD y NEW

Dentro de un trigger pueden utilizarse dos palabras especiales.

## NEW

Representa los valores nuevos del registro.

Ejemplo:

```sql
NEW.Nombre
NEW.Salario
```

Se utiliza en:

- INSERT
- UPDATE

---

## OLD

Representa los valores anteriores del registro.

Ejemplo:

```sql
OLD.Nombre
OLD.Salario
```

Se utiliza en:

- UPDATE
- DELETE

---

# Ejemplo de UPDATE

```sql
CREATE TRIGGER trg_cambio_salario
AFTER UPDATE
ON Empleados
FOR EACH ROW
BEGIN
    INSERT INTO Registro
    VALUES ('Se modificó un salario.');
END;
```

Cada vez que un salario cambie, el trigger registrará el evento.

---

# Eliminar un Trigger

```sql
DROP TRIGGER nombre_trigger;
```

Ejemplo:

```sql
DROP TRIGGER trg_nuevo_empleado;
```

---

# Mostrar Triggers

En MySQL:

```sql
SHOW TRIGGERS;
```

Muestra todos los triggers de la base de datos.

---

# Ventajas

- Automatizan tareas repetitivas.
- Mantienen la integridad de los datos.
- Permiten crear registros de auditoría.
- Reducen la necesidad de escribir código repetido en las aplicaciones.

---

# Desventajas

- Pueden dificultar la comprensión del funcionamiento de la base de datos.
- Si existen muchos triggers, el rendimiento puede verse afectado.
- Son más difíciles de depurar cuando ocurre un error.

---

# ¿Cuándo usar un Trigger?

Los triggers son útiles cuando se necesita:

- Validar información automáticamente.
- Registrar cambios en una tabla.
- Mantener historiales.
- Actualizar otras tablas después de una operación.
- Aplicar reglas de negocio dentro de la base de datos.

---

# Buenas prácticas

- Crear triggers solo cuando sean realmente necesarios.
- Mantener su lógica lo más simple posible.
- Utilizar nombres descriptivos.
- Documentar claramente qué hace cada trigger.
- Evitar que un trigger ejecute acciones innecesarias o muy complejas.

---

# Ejemplo completo

```sql
CREATE TABLE Empleados (
    ID INT PRIMARY KEY,
    Nombre VARCHAR(50)
);

CREATE TABLE Registro (
    Mensaje VARCHAR(100)
);

CREATE TRIGGER trg_nuevo_empleado
AFTER INSERT
ON Empleados
FOR EACH ROW
BEGIN
    INSERT INTO Registro
    VALUES ('Nuevo empleado agregado.');
END;

INSERT INTO Empleados
VALUES (1,'Juan');

SELECT * FROM Registro;
```

Resultado:

| Mensaje |
|----------|
| Nuevo empleado agregado. |

---

# Resumen

| Comando | Descripción |
|----------|-------------|
| `CREATE TRIGGER` | Crea un trigger. |
| `BEFORE` | Ejecuta el trigger antes de la operación. |
| `AFTER` | Ejecuta el trigger después de la operación. |
| `SHOW TRIGGERS` | Muestra los triggers existentes. |
| `DROP TRIGGER` | Elimina un trigger. |

---

# Conceptos clave

- Un **Trigger** es un bloque de código que se ejecuta automáticamente cuando ocurre un `INSERT`, `UPDATE` o `DELETE`.
- Puede ejecutarse **antes (BEFORE)** o **después (AFTER)** de la operación.
- Utiliza **NEW** para acceder a los nuevos valores y **OLD** para acceder a los valores anteriores.
- Es una herramienta útil para automatizar tareas, validar datos y mantener la integridad de la base de datos.