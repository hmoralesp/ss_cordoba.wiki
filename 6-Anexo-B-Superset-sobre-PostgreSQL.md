Al instalar Superset usando el tipo de instalación sobre un venv de Python, por defecto usara la Base de datos SQLite para almacenar los ejemplos y metadata de tableros y gráficos correspondientes a  Superset.

Este anexo pretende ser una guía para la instalación de PostgreSQL sobre un ambiente Linux usando la distribución Debian 9. 

### PostgreSQL

Crear un archivo con el siguiente comando:

Agregar la siguiente línea al archivo:

Ejecutar los siguientes comandos:

Instalar PostgreSQL con el comando:

Una vez finalizado se podrá observar que el servicio ya está ejecutándose.

Por defecto las credenciales de acceso a la base de datos son:
* Host: 127.0.0.1
* Port: 5432
* User: postgres
* Password: postgres
* Database: postgres


### Superset

Una vez finalizada la instalacion de superset y previo a inicializarlo 
se debe realizar la configuracion para que use PostgreSQL.

Se utilizara los siguientes datos de la base de datos. HOST, USER, PASSWORD, PORT y DATABASE. Se debe de formar la siguiente URL usando los datos mencionados anteriormente:

* SQLALCHEMY_DATABASE_URI = postgresql://USER: PASSWORD@HOST/DATABASE

Tal configuración debe ser modificada en el archivo config.py, se comenta la línea de conexión a SQLite y escribe la que se generó anteriormente

Por últimos pasos:
Se crea el usuario admin
* fabmanager create-admin --app superset

Se inicializa la Base de datos
* superset db upgrade
Se cargan los ejemplos 
* superset load_examples
Se inicia el servidor escuchando e puerto 8088
* superset init
* superset runserver -p 8088




