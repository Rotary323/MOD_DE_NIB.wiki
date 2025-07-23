# Guía de Estudio FUERTE para Examen Oral de Bases de Datos

**Estructura del Examen**  
- 60 preguntas en total, te harán solo 3 (2 normales y 1 difícil).
- Preguntas al azar.
- Temas principales:  
  - DDL en Bases de Datos  
  - Normalización  
  - Sentencias DDL (ver imágenes 1 y 2)  
  - Comandos DDL para modificar BD  
  - Teoría de búsquedas  
  - DML en Bases de Datos  

---

## 1. Conceptos Fundamentales

### ¿Qué es una Base de Datos?
- Conjunto organizado de datos, normalmente almacenados y accesibles electrónicamente desde un sistema informático.
- Un SGBD (Sistema de Gestión de Bases de Datos) permite crear, gestionar y manipular BD.
- Ejemplo de SGBD: MySQL, PostgreSQL, Oracle, SQL Server.

### Tipos de Lenguajes en BD
- **DDL (Data Definition Language):** Define y modifica la estructura (esquema) de la BD.
- **DML (Data Manipulation Language):** Manipula los datos (consulta, inserta, actualiza, elimina).
- **DCL (Data Control Language):** Controla permisos y seguridad (GRANT, REVOKE).
- **TCL (Transaction Control Language):** Controla transacciones (COMMIT, ROLLBACK, SAVEPOINT).

---

## 2. DDL: Data Definition Language

### Sentencias principales DDL (ver Imágenes 1 y 2)
- **CREATE DATABASE:** Crea una nueva base de datos.
- **CREATE TABLE:** Crea una nueva tabla.
- **ALTER TABLE:** Modifica la estructura de una tabla (agregar/eliminar/modificar columnas).
- **DROP DATABASE/TABLE:** Elimina una base de datos/tabla.
- **CREATE/DROP INDEX:** Crea o elimina índices para optimizar búsquedas.
- **CREATE VIEW/DROP VIEW:** Crea o elimina vistas.
- **CREATE PROCEDURE:** Crea procedimientos almacenados.
- **CREATE TRIGGER:** Crea disparadores que ejecutan acciones automáticas.
- **CREATE USER:** Agrega usuarios.
- **GRANT/REVOKE:** Otorga o quita permisos.

#### Ejemplos de uso:
```sql
-- Crear base de datos y tabla
CREATE DATABASE inventario;
USE inventario;
CREATE TABLE productos (
  id INT PRIMARY KEY,
  nombre VARCHAR(100),
  precio DECIMAL(8,2),
  stock INT
);

-- Alterar tabla
ALTER TABLE productos ADD COLUMN descripcion TEXT;
ALTER TABLE productos DROP COLUMN stock;
ALTER TABLE productos RENAME TO articulos;
ALTER TABLE articulos MODIFY COLUMN nombre VARCHAR(150);

-- Eliminar tabla/base de datos
DROP TABLE articulos;
DROP DATABASE inventario;

-- Índices
CREATE INDEX idx_precio ON productos(precio);
DROP INDEX idx_precio ON productos;

-- Vistas
CREATE VIEW vista_productos_caros AS
SELECT nombre, precio FROM productos WHERE precio > 1000;
DROP VIEW vista_productos_caros;

-- Procedimientos almacenados
CREATE PROCEDURE aumentar_precios(IN incremento DECIMAL(8,2))
BEGIN
  UPDATE productos SET precio = precio + incremento;
END;

-- Disparadores
CREATE TRIGGER actualiza_stock AFTER UPDATE ON productos
FOR EACH ROW
BEGIN
  INSERT INTO log_stock(id_producto, cambio) VALUES (NEW.id, NEW.stock - OLD.stock);
END;

-- Usuarios y permisos
CREATE USER 'usuario1' IDENTIFIED BY 'contrasena';
GRANT SELECT, INSERT ON inventario.productos TO 'usuario1';
REVOKE INSERT ON inventario.productos FROM 'usuario1';
```

---

## 3. Normalización en Base de Datos

### ¿Qué es y para qué sirve?
- Proceso para organizar los datos y evitar redundancia e inconsistencia.
- Se logra dividiendo las tablas y definiendo relaciones.

### Formas Normales:
- **1FN (Primera Forma Normal):** Eliminar grupos repetitivos, cada campo debe ser atómico.
- **2FN (Segunda Forma Normal):** Cumple 1FN y cada atributo no clave depende totalmente de la clave primaria.
- **3FN (Tercera Forma Normal):** Cumple 2FN y los atributos no clave son independientes entre sí.

### Ejemplo de Normalización:
1. Tabla no normalizada:  
   | ID | Nombre | Teléfonos      |
   |----|--------|----------------|
   | 1  | Ana    | 111, 222       |
2. 1FN:  
   | ID | Nombre | Teléfono       |
   |----|--------|----------------|
   | 1  | Ana    | 111            |
   | 1  | Ana    | 222            |

3. 2FN (asumiendo clave compuesta):  
   | ID | Nombre |
   |----|--------|
   | 1  | Ana    |

   | ID | Teléfono |
   |----|----------|
   | 1  | 111      |
   | 1  | 222      |

4. 3FN (agregar dirección como tabla separada):  
   | ID | Nombre |
   |----|--------|
   | 1  | Ana    |

   | ID | Teléfono |
   |----|----------|
   | 1  | 111      |
   | 1  | 222      |

   | ID | Dirección     |
   |----|--------------|
   | 1  | Calle 123     |

### Más ejemplos de normalización:
Supón la tabla de pedidos:
| PedidoID | Cliente | Producto | PrecioProducto |
|----------|---------|----------|---------------|
| 1        | Ana     | Lápiz    | 10            |
| 1        | Ana     | Goma     | 5             |
| 2        | Juan    | Lápiz    | 10            |

- 1FN: Separar productos y precios en filas diferentes.
- 2FN: Separar tabla de productos y tabla de pedidos.
- 3FN: Separar precios de productos a una tabla propia.

---

## 4. Comandos DDL para Modificar BD

### Alterar tablas y atributos:
```sql
ALTER TABLE empleados ADD columna_nueva INT;
ALTER TABLE empleados DROP COLUMN columna_nueva;
ALTER TABLE empleados RENAME TO trabajadores;
ALTER TABLE empleados MODIFY COLUMN nombre VARCHAR(150);
ALTER TABLE empleados CHANGE COLUMN nombre nombre_completo VARCHAR(150);
```
- **ALTER TABLE:** Cambia la estructura de una tabla.
- **RENAME TO:** Cambia el nombre de la tabla.
- **ADD/DROP/MODIFY/CHANGE COLUMN:** Añade, elimina o modifica columnas.

### Ejemplo avanzado:
```sql
-- Agregar clave foránea
ALTER TABLE pedidos ADD CONSTRAINT fk_cliente FOREIGN KEY (id_cliente) REFERENCES clientes(id);

-- Cambiar el tipo de una columna
ALTER TABLE empleados MODIFY COLUMN salario DECIMAL(10,2);

-- Eliminar clave foránea
ALTER TABLE pedidos DROP FOREIGN KEY fk_cliente;
```

---

## 5. Teoría: Búsquedas en Bases de Datos

### ¿Cómo funcionan las búsquedas?
- Utilizan **índices** para localizar datos rápidamente.
- Consulta típica: `SELECT * FROM tabla WHERE condicion;`
- Sin índice, las búsquedas son más lentas (escaneo completo de la tabla).
- Índices: Estructuras como B-Trees para agilizar búsquedas sobre columnas.

### Ejemplo:
```sql
SELECT nombre FROM empleados WHERE id = 5;
```
- Si `id` es índice, la búsqueda es muy rápida.

### Ejemplo de búsqueda compuesta (con JOIN e índice):
```sql
SELECT c.nombre, p.fecha
FROM clientes c
JOIN pedidos p ON c.id = p.id_cliente
WHERE p.fecha > '2025-01-01';
```
- Si hay índice en `p.fecha` e `id_cliente`, la búsqueda mejora mucho.

### Documentación recomendada:
- [MySQL: Índices](https://dev.mysql.com/doc/refman/8.0/en/mysql-indexes.html)
- [PostgreSQL: Query Planning](https://www.postgresql.org/docs/current/planner-optimizer.html)

---

## 6. DML: Data Manipulation Language

### Comandos principales:
- **INSERT INTO:** Inserta datos en la tabla.
- **UPDATE:** Modifica datos existentes.
- **DELETE:** Elimina datos.
- **SELECT:** Consulta datos.

#### Ejemplos:
```sql
-- Insertar un registro
INSERT INTO usuarios (id, nombre) VALUES (1, 'Ana');

-- Insertar varios registros
INSERT INTO usuarios (id, nombre) VALUES (2, 'Juan'), (3, 'Luis');

-- Actualizar un registro
UPDATE usuarios SET nombre = 'Juan Pérez' WHERE id = 1;

-- Actualizar varios campos
UPDATE usuarios SET nombre = 'Luis', edad = 30 WHERE id = 3;

-- Eliminar un registro
DELETE FROM usuarios WHERE id = 1;

-- Eliminar todos los datos de la tabla (pero no la tabla)
DELETE FROM usuarios;

-- Seleccionar datos
SELECT * FROM usuarios;
SELECT nombre FROM usuarios WHERE edad > 20;
SELECT COUNT(*) FROM usuarios;
```

### Ejemplo avanzado de SELECT:
```sql
SELECT nombre, COUNT(*) AS cantidad
FROM usuarios
GROUP BY nombre
HAVING cantidad > 1
ORDER BY cantidad DESC;
```

### Documentación recomendada:
- [SQL DML - W3Schools](https://www.w3schools.com/sql/sql_dml.asp)
- [MySQL: DML Statements](https://dev.mysql.com/doc/refman/8.0/en/sql-statements.html)

---

## 7. Consejos para el Examen Oral

- Practica explicaciones breves y claras de cada comando y concepto.
- Prepara ejemplos rápidos para cada sentencia.
- Estudia definiciones y diferencias entre DDL y DML.
- Repasa las formas normales y justifica su uso.
- Ten claros los comandos para modificar y consultar la BD.
- Prepara una pregunta difícil: Por ejemplo, explicar cómo funciona un índice o cómo normalizar una tabla compleja.
- Si te preguntan un comando avanzado, menciona parámetros y variantes.

---

## 8. Preguntas Difíciles Probables

- Explica la diferencia entre un índice único y no único.
- ¿Cómo aseguras la integridad referencial en una BD?
- ¿Qué pasos sigues para normalizar una tabla a 3FN?
- Explica el proceso y consecuencias de un ALTER TABLE sobre una tabla con millones de registros.
- ¿Qué es un deadlock y cómo lo resuelves?
- ¿Cuál es la diferencia entre DELETE, TRUNCATE y DROP?
- ¿Cómo optimizarías una búsqueda lenta en una tabla muy grande?

---

## 9. Recursos Visuales

<img width="1249" height="765" alt="DDL1" src="https://github.com/user-attachments/assets/ab751d56-a46b-4e7a-b9f4-d6f9e45f63d0" />
<img width="1252" height="250" alt="DDL2" src="https://github.com/user-attachments/assets/8050db62-0a0c-4a30-9852-4fc45669a6c2" />

Repasa cada comando de las imágenes para tenerlos listos en tu memoria.

---

## 10. Recursos y Documentos Útiles

- [Manual de SQL de MySQL](https://dev.mysql.com/doc/)
- [PostgreSQL: Documentation](https://www.postgresql.org/docs/)
- [W3Schools SQL Tutorial](https://www.w3schools.com/sql/)
- [SQLBolt: Aprender SQL Interactivo](https://sqlbolt.com/)
- [Oracle SQL Documentation](https://docs.oracle.com/en/database/oracle/oracle-database/)

---

### ¡Suerte en tu examen! Si te preparas con esta guía, tendrás argumentos sólidos para responder tanto preguntas normales como difíciles.