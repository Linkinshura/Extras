# Vistas (VIEW) en SQL

## ¿Qué es una Vista?

Una **Vista (VIEW)** es una **tabla virtual** creada a partir del resultado de una consulta (`SELECT`). A diferencia de una tabla normal, una vista **no almacena los datos**, sino que muestra los datos obtenidos de una o más tablas cada vez que se consulta.

Las vistas permiten simplificar consultas complejas, mejorar la seguridad y facilitar el acceso a la información.

---

# ¿Cómo funciona una Vista?

Cuando se crea una vista, SQL guarda únicamente la consulta que la define.

Cada vez que se ejecuta:

```sql
SELECT * FROM nombre_vista;
```

el sistema vuelve a ejecutar automáticamente la consulta original y muestra los datos más recientes.

---

# Sintaxis

```sql
CREATE VIEW nombre_vista AS
SELECT columnas
FROM tabla
WHERE condicion;
```

---

# Ejemplo

Supongamos la siguiente tabla:

## Empleados

| ID | Nombre | Departamento | Salario |
|----|---------|--------------|----------|
| 1 | Juan | Ventas | 900 |
| 2 | Ana | Sistemas | 1500 |
| 3 | Pedro | Sistemas | 1700 |
| 4 | María | Ventas | 1100 |

Creamos una vista con los empleados del departamento de Sistemas.

```sql
CREATE VIEW VistaSistemas AS
SELECT Nombre, Salario
FROM Empleados
WHERE Departamento = 'Sistemas';
```

Ahora podemos consultar la vista:

```sql
SELECT * FROM VistaSistemas;
```

Resultado:

| Nombre | Salario |
|----------|----------|
| Ana | 1500 |
| Pedro | 1700 |

---

# Consultar una Vista

Una vista se consulta exactamente igual que una tabla.

```sql
SELECT * FROM VistaSistemas;
```

También se pueden aplicar filtros.

```sql
SELECT *
FROM VistaSistemas
WHERE Salario > 1600;
```

Resultado:

| Nombre | Salario |
|----------|----------|
| Pedro | 1700 |

---

# Actualizar una Vista

Si cambian los datos de la tabla original, la vista también cambia automáticamente.

Ejemplo:

```sql
UPDATE Empleados
SET Salario = 1800
WHERE Nombre = 'Ana';
```

Luego:

```sql
SELECT * FROM VistaSistemas;
```

Resultado:

| Nombre | Salario |
|----------|----------|
| Ana | 1800 |
| Pedro | 1700 |

No es necesario volver a crear la vista.

---

# Modificar una Vista

En MySQL se utiliza:

```sql
CREATE OR REPLACE VIEW VistaSistemas AS
SELECT Nombre, Salario
FROM Empleados
WHERE Salario >= 1500;
```

La vista anterior será reemplazada por la nueva definición.

---

# Eliminar una Vista

```sql
DROP VIEW VistaSistemas;
```

Esto elimina únicamente la vista.

La tabla original permanece intacta.

---

# Ventajas

- Simplifican consultas complejas.
- Permiten reutilizar consultas frecuentes.
- Mejoran la organización del código.
- Ayudan a proteger información sensible mostrando solo determinadas columnas.
- Siempre muestran los datos actualizados de las tablas originales.

---

# Desventajas

- No almacenan datos propios.
- Algunas vistas no permiten realizar operaciones como `INSERT`, `UPDATE` o `DELETE`.
- Si la consulta es muy compleja, puede afectar el rendimiento.

---

# ¿Cuándo usar una Vista?

Las vistas son útiles cuando:

- Se utiliza la misma consulta muchas veces.
- Se quiere ocultar información confidencial.
- Se necesita simplificar consultas con muchos `JOIN`.
- Se desea mostrar solo parte de una tabla a determinados usuarios.

---

# Buenas prácticas

- Asignar nombres descriptivos a las vistas.
- Evitar crear vistas innecesariamente complejas.
- Utilizar vistas para consultas frecuentes.
- Documentar el propósito de cada vista.

---

# Ejemplo completo

```sql
CREATE TABLE Empleados (
    ID INT PRIMARY KEY,
    Nombre VARCHAR(50),
    Departamento VARCHAR(30),
    Salario DECIMAL(10,2)
);

INSERT INTO Empleados VALUES
(1,'Juan','Ventas',900),
(2,'Ana','Sistemas',1500),
(3,'Pedro','Sistemas',1700),
(4,'María','Ventas',1100);

CREATE VIEW VistaSistemas AS
SELECT Nombre, Salario
FROM Empleados
WHERE Departamento = 'Sistemas';

SELECT * FROM VistaSistemas;
```

---

# Resumen

| Comando | Descripción |
|----------|-------------|
| `CREATE VIEW` | Crea una vista. |
| `SELECT` | Consulta la vista. |
| `CREATE OR REPLACE VIEW` | Modifica una vista existente. |
| `DROP VIEW` | Elimina una vista. |

---

# Conceptos clave

- Una **vista es una tabla virtual**.
- **No almacena datos**, almacena una consulta.
- Siempre muestra la información más actual de las tablas originales.
- Facilita consultas repetitivas y mejora la seguridad al restringir la información visible.