# Índices (INDEX) en SQL

## ¿Qué es un Índice?

Un **índice (INDEX)** es una estructura que permite **acelerar la búsqueda de datos** dentro de una tabla.

Su funcionamiento es similar al índice de un libro: en lugar de recorrer todas las páginas para encontrar un tema, se consulta el índice para ir directamente a la información buscada.

Los índices mejoran el rendimiento de las consultas (`SELECT`), especialmente en tablas con una gran cantidad de registros.

---

# ¿Cómo funciona un Índice?

Sin un índice, la base de datos debe revisar cada fila de la tabla hasta encontrar los datos solicitados.

Con un índice, el sistema utiliza una estructura optimizada para localizar rápidamente la información sin recorrer toda la tabla.

Esto reduce considerablemente el tiempo de búsqueda.

---

# Sintaxis

```sql
CREATE INDEX nombre_indice
ON nombre_tabla (columna);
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

Creamos un índice sobre la columna `Nombre`.

```sql
CREATE INDEX idx_nombre
ON Empleados (Nombre);
```

Ahora las búsquedas por nombre serán más rápidas.

```sql
SELECT *
FROM Empleados
WHERE Nombre = 'Ana';
```

---

# Índice Único (UNIQUE INDEX)

Un índice único garantiza que los valores de una columna no se repitan.

```sql
CREATE UNIQUE INDEX idx_email
ON Usuarios (Email);
```

Si se intenta insertar un correo ya existente, la base de datos generará un error.

---

# Índice Compuesto

Un índice compuesto incluye dos o más columnas.

```sql
CREATE INDEX idx_departamento_salario
ON Empleados (Departamento, Salario);
```

Es útil cuando las consultas utilizan varias columnas al mismo tiempo.

Ejemplo:

```sql
SELECT *
FROM Empleados
WHERE Departamento = 'Sistemas'
AND Salario > 1500;
```

---

# Mostrar los Índices de una Tabla

En MySQL:

```sql
SHOW INDEX
FROM Empleados;
```

Esto muestra todos los índices creados para la tabla.

---

# Eliminar un Índice

En MySQL:

```sql
DROP INDEX idx_nombre
ON Empleados;
```

Solo se elimina el índice; los datos de la tabla permanecen sin cambios.

---

# Ventajas

- Aceleran las consultas `SELECT`.
- Mejoran el rendimiento de búsquedas y filtros.
- Hacen más rápidas las operaciones de ordenamiento (`ORDER BY`).
- Mejoran el rendimiento de algunas operaciones `JOIN`.

---

# Desventajas

- Ocupan espacio adicional en la base de datos.
- Hacen que las operaciones `INSERT`, `UPDATE` y `DELETE` sean un poco más lentas, ya que el índice también debe actualizarse.
- Crear demasiados índices puede afectar el rendimiento general.

---

# ¿Cuándo usar un Índice?

Es recomendable crear índices en columnas que:

- Se utilizan frecuentemente en cláusulas `WHERE`.
- Se usan en `JOIN`.
- Se emplean para ordenar resultados con `ORDER BY`.
- Contienen muchos valores diferentes.

No suele ser recomendable crear índices en columnas con muy pocos valores distintos, como un campo que solo almacena "Sí" y "No".

---

# Buenas prácticas

- Crear índices solo cuando sean necesarios.
- No crear índices duplicados.
- Utilizar nombres descriptivos para los índices.
- Revisar periódicamente si los índices realmente mejoran el rendimiento.

---

# Ejemplo completo

```sql
CREATE TABLE Empleados (
    ID INT PRIMARY KEY,
    Nombre VARCHAR(50),
    Departamento VARCHAR(30),
    Salario DECIMAL(10,2)
);

CREATE INDEX idx_nombre
ON Empleados (Nombre);

CREATE INDEX idx_departamento_salario
ON Empleados (Departamento, Salario);

SELECT *
FROM Empleados
WHERE Nombre = 'Ana';

SELECT *
FROM Empleados
WHERE Departamento = 'Sistemas'
AND Salario > 1500;
```

---

# Resumen

| Comando | Descripción |
|----------|-------------|
| `CREATE INDEX` | Crea un índice. |
| `CREATE UNIQUE INDEX` | Crea un índice único. |
| `SHOW INDEX` | Muestra los índices de una tabla. |
| `DROP INDEX` | Elimina un índice. |

---

# Conceptos clave

- Un **índice** mejora la velocidad de las consultas.
- Funciona como el índice de un libro, permitiendo encontrar información rápidamente.
- Los índices ocupan espacio adicional y ralentizan ligeramente las operaciones de modificación de datos.
- Deben utilizarse en columnas que se consultan con frecuencia para obtener el mayor beneficio.