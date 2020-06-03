## Guía de instalación

Requisitos:
Detener servicio de Superset

Para instalar los cambios al código fuente de Superset sera necesario realizar una serie de pasos que se detalla a continuación:

1.- Clonar el proyecto  https://github.com/hmoralesp/ss_cordoba.git o descargar los archivos del repositorio

2.- Localizar la ruta de instalación de Superset dentro del servidor
(Esta guía asume un path relativo dado de la siguiente forma ~/superset   )

3.- Copiar los archivos de la carpeta  release_superset hacia el path de instalación de Superset respetando las ubicaciones:

* cp Diverging.css 		~/superset/static/assets/src/visualizations/
* cp Diverging.jsx 		~/superset/static/assets/src/visualizations/
* cp index.js 			~/superset/static/assets/src/visualizations/
* cp visTypes.js 			~/superset/static/assets/src/explore/
* cp diverging.png 		~/superset/static/assets/images/viz_thumbnails/
* cp viz.py 		        ~/superset/
* cp controls.jsx 		~/superset/static/assets/src/explore/
* cp big_number.js 		~/superset/static/assets/src/visualizations/
* cp variables.less 		~/superset/static/assets/stylesheets/less/cosmo/
* cp index.less 			~/superset/static/assets/stylesheets/less/
* cp gob-cba-logo-1.png 	        ~/superset/static/assets/images/
* cp base.html 	        ~/superset/templates/superset/
* cp superset-logo@2x.png   ~/superset/static/assets/images/
* cp navbar.html ~/superset/templates/appbuilder

4.- Dentro del directorio ~/superset/static/assets/ ejecutar el comando: 
* sudo yarn
* sudo npm run prod

5.- Levantar servicio de superset






**Nota. El release proporcionado esta destinado para la versión de Superset 0.27, no se garantiza su funcionalidad en versiones anteriores o posteriores debido a que la comunidad de Superset realiza cambios de estructura en cada versión. **