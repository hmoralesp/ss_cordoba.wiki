La version 0.27 de Superset no cuenta con la opción de realizar filtros  a las consultas SQL por rol de forma nativa.
Pero existe una forma de poder realizar esta funcionalidad agregando unas cuantas lineas a las consultas SQL que se agregan en superset. 

Sera necesario sustituir el archivo jinja_context.py por el que se encuentra en este repositorio dentro de la carpeta _filters_rol_. El archivo se coloca en ~/superset a nivel del archivo viz.py

Dentro del archivo se encuentra una función llamada get_filters_by_rol el cual contiene una variable denominada filters y en ella se especifica los filtros que se aplican por rol.



![](https://i.ibb.co/JBc0n4w/sql-5.png)

Ejemplo de funcionalidad:

1.- Dentro de SQL Lab se escribe una consulta sql y dentro de la clausula Where se agrega
la condicion _true and {{filters_by_rol()}}_


![](https://i.ibb.co/2Y7NSrN/sql.png)

![](https://i.ibb.co/8B0sZrv/sql-1.png)


2.- Se genera una nueva vizualizacion y un dashboard a partir del query escrito anteriormente.

3.- Se configura en el archivo jinja_context.py que roles aplican filtros. 
Para caso de ejemplo se configura de la siguiente forma:
*     filters['test_cordoba_1']                 = " centro = 'Hospital Cordoba' "
*     filters['test_cordoba_uti_rol']           = " centro = 'Hospital Cordoba' and servicio = 'UTI' and seccion='UTI' "

Nota: Para aplicar los cambios sera necesario que se reinicie servicios de superset.

4.- Crear el usuario  test_cordoba y que tenga asignado el rol test_cordoba_1

5.- Crear el usuario  test_cordoba_uti y que tenga asignado el rol test_cordoba_uti_rol

Nota: Se asumen que se tiene creado el usuario admin con rol admin

6.- Iniciar sesion con el usuario admin y ver el dashboard creado anteriormente

![](https://i.ibb.co/gzYQN7R/sql-6.png)

7.- Iniciar sesion con el usuario test_cordoba y ver el dashboard creado anteriormente

![](https://i.ibb.co/gPJdFZL/sql-7.png)

8.- Iniciar sesion con el usuario test_cordoba_uti y ver el dashboard creado anteriormente

![](https://i.ibb.co/XWw7bZC/sql-8.png)

Para los tres escenarios, el dashboard muestra el dato de distinta manera,  debido a que se  verifica que rol tiene el usuario  y le aplica el filtro a la consulta SQL.

Para validar que muestre los datos de forma correcta, se ejecuta la consulta sql por cada usuario.


![](https://i.ibb.co/1KrmrdR/sql-2.png)

![](https://i.ibb.co/B322npZ/sql-3.png)

![](https://i.ibb.co/DtDsKmN/sql-4.png)

