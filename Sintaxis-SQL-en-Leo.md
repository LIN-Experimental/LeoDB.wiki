# # 📖 Funciones en LeoDB (SQL-like)
## 1️⃣ Funciones de agregación (colección de valores)

Estas funciones operan sobre múltiples documentos y devuelven un único valor por grupo o por toda la colección.
La sintaxis típica es:

`SELECT FUNC(*.Campo) FROM Coleccion`


O combinadas con GROUP BY:

`SELECT Categoria, FUNC(*.Precio)
FROM Productos
GROUP BY Categoria`

## Funciones disponibles

SUM(*.x) → suma de todos los valores numéricos.

SELECT SUM(*.Age) FROM Users

AVG(*.x) → promedio de valores.

MIN(*.x) → valor mínimo.

MAX(*.x) → valor máximo.

COUNT(*.x) → cuenta los valores no nulos.

FIRST(*.x) → primer valor encontrado.

LAST(*.x) → último valor encontrado.

ANY(*.x) → true si hay al menos un valor.

### 📌 Ejemplo:

`SELECT Department, AVG(*.Salary) AS AvgSalary, MAX(*.Salary) AS MaxSalary`
FROM Employees
GROUP BY Department`

## 2️⃣ Funciones escalares (valor por valor)

Se aplican a cada documento de manera individual, transformando el valor de un campo.
La sintaxis es:

SELECT FUNC(Campo) 
FROM Coleccion

Ejemplos de funciones escalares
### 🔤 Texto

TRIM(x) → elimina espacios al inicio y fin.

SELECT TRIM(Alias) FROM Users


LTRIM(x), RTRIM(x) → eliminan espacios a izquierda/derecha.

LOWER(x), UPPER(x) → convierte a minúsculas/mayúsculas.

SUBSTRING(x, start, length) → subcadena.

REPLACE(x, old, new) → reemplazo.

INDEXOF(x, search) → posición de cadena.

JOIN(array, sep) → une valores en string.

SPLIT(x, sep) → separa string en array.

### 📊 Matemáticas

ABS(x) → valor absoluto.

ROUND(x, n) → redondeo a n decimales.

POW(x, y) → potencia.

### 🕒 Fechas

YEAR(date), MONTH(date), DAY(date).

HOUR(date), MINUTE(date), SECOND(date).

DATEADD(interval, n, date) → sumar tiempo.

DATEDIFF(interval, d1, d2) → diferencia.

TO_UTC(date) / TO_LOCAL(date) → conversión.

### 🔧 Utilidades

JSON('{a:1}') → parsea JSON.

EXTEND(doc, {field: value}) → extiende documento.

LENGTH(x) → longitud de string/array/document.

RANDOM() → número aleatorio.

COALESCE(a, b) → devuelve a si no es null, si no b.

## 📌 Ejemplo:

SELECT Name, YEAR(BirthDate) AS BirthYear, LENGTH(Alias) AS AliasLen
FROM Users
