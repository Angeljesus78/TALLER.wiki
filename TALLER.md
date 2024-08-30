5.¿Que es una llave primaria en base de datos? y un ejemplo.

R// Una clave primaria comprende de esta manera una columna o conjunto 
de columnas. No puede haber dos filas en una tabla que tengan la misma
 clave primaria. Ejemplos de claves primarias son DNI (asociado a una persona) o ISBN (asociado a un libro)

6.¿Qué es una llave foránera en base de datos? y un ejemplo.

R// Una clave foránea es una columna o un conjunto de columnas en una tabla cuyos
 valores corresponden a los valores de la clave primaria de otra tabla. Para
 poder añadir una fila con un valor de clave foránea específico, debe existir
 una fila en la tabla relacionada con el mismo valor de clave primaria.

7.¿Qué es la normalización en base de datos?

R// La normalización de bases de datos en simples palabras es organizar
 nuestro conjunto de datos para evitar redundancias y duplicaciones. En
 este artículo desarrollaremos el proceso de normalizar una base de datos 
y detallaremos por qué debemos hacerlo.

8.¿Que es el modelo entidad relación en una base de datos?

R//Atributos: Los atributos, componente fundamental de cada modelo entidad-relación, nos
 permiten describir las propiedades que tiene cada entidad. “Nombre”,
 “Primer Apellido”, “Segundo Apellido”, ”Fecha de nacimiento”, “Género” o “Segmento
 de valor” serán atributos de la entidad “Cliente”.

9.¿Que es SQL en base de datos?

R// SQL bases de datos, también conocidas como bases de datos relacionales,
 son sistemas que almacenan colecciones de tablas y organizan conjuntos
 estructurados de datos en un formato de columnas y filas tabulares, similar al de una hoja de cálculo.

10.¿Qué función realiza el comando SQL. INSERT en una base de datos?

R// Puede usar la instrucción INSERT INTO para agregar un único registro
 a una tabla mediante la sintaxis de la consulta de datos anexados de
 un único registro como se indicó anteriormente. En este caso, el código
 especifica el nombre y valor de cada campo del registro.

11.¿Qué función realiza el comando SQL UPDATE en una base de datos y ejemplo?

R// El comando SQL UPDATE se utiliza para modificar registros existentes en una tabla de una base de datos. Su función principal es cambiar los valores de una o más columnas en filas que cumplan con una condición específica.
La sintaxis básica del comando UPDATE es:
sqlCopyUPDATE nombre_tabla
SET columna1 = valor1, columna2 = valor2, ...
WHERE condición;
Veamos un ejemplo práctico:
Supongamos que tenemos una tabla llamada "empleados" con los siguientes datos:
Copyid | nombre  | salario | departamento
---+---------+---------+--------------
1  | Ana     | 50000   | Ventas
2  | Carlos  | 55000   | Marketing
3  | Elena   | 52000   | Ventas
4  | David   | 60000   | IT
Aquí tienes algunos ejemplos de cómo usar el comando UPDATE:

Actualizar un solo registro:
sqlCopyUPDATE empleados
SET salario = 53000
WHERE id = 1;
Este comando aumentará el salario de Ana a 53000.
Actualizar múltiples columnas
12.¿Qué función realiza el comando SQL SELECT en una base de datos y ejemplo?

R// El comando SQL SELECT es uno de los más fundamentales y ampliamente utilizados en SQL. Su función principal es recuperar datos de una o más tablas en una base de datos. Permite consultar y filtrar información específica según los criterios que se definan.
Las principales funciones del comando SELECT incluyen:

Recuperar datos de una o múltiples tablas
Filtrar registros basándose en condiciones específicas
Ordenar los resultados
Agrupar datos
Realizar cálculos sobre los datos

La sintaxis básica del comando SELECT es:
sqlCopySELECT columna1, columna2, ...
FROM nombre_tabla
WHERE condición;
Veamos un ejemplo práctico:
Supongamos que tenemos una tabla llamada "productos" con los siguientes datos:
Copyid | nombre      | precio | categoria
---+-------------+--------+----------
1  | Laptop      | 800    | Electrónica
2  | Smartphone  | 500    | Electrónica
3  | Camisa      | 30     | Ropa

13.¿Qué función realiza el comando SQL DELECT en una base de datos y ejemplo?

R// El comando SQL DELETE se utiliza para eliminar registros existentes en una tabla de una base de datos. Su función principal es borrar una o más filas de una tabla que cumplan con una condición específica.
La sintaxis básica del comando DELETE es la siguiente:
sqlCopyDELETE FROM nombre_tabla
WHERE condición;
Aquí tienes un ejemplo práctico:
Supongamos que tenemos una tabla llamada "empleados" con los siguientes datos:
Copyid | nombre  | edad | departamento

1  | Ana     | 28   | Ventas
2  | Carlos  | 35   | Marketing
3  | Elena   | 42   | Ventas
4  | David   | 31   | IT
Si quisiéramos eliminar a todos los empleados del departamento de Ventas, usaríamos el siguiente comando DELETE:
sqlCopyDELETE FROM empleados
WHERE departamento = 'Ventas';
Después de ejecutar este comando, la tabla quedaría así:
Copyid | nombre  | edad | departamento