El release agrega un nuevo tipo de visualización. El cual muestra las diferencias de porcentajes de cada genero
Hombres y Mujeres

![](https://i.ibb.co/Jyq4vXg/diverging.png)


![](https://i.ibb.co/mFFnnBk/diverging-2.png)

Los archivos modificados son los siguientes:

* Diverging.css
* Diverging.jsx
* index.js
* visTypes.js
* diverging.png
* viz.py

Para hacer uso de la vizualizacion requiere de una consulta SQL con dos columnas importantes.
* Genero
* Edad


Ejemplo:

* Genero-----Edad
* Hombre------25
* Mujer-------25
* Mujer-------85

Es requisito usar los controles de Superset  _Group by_ y _Metrics_

Usando el ejemplo anterior quedaria de la siguiente manera:

* Group by:    Genero , Edad
* Metrics:     SUM(Edad)

El chart hara los calculos de porcentajes en cada rango de edad.

Note: Es importante que en la columna genero contenga los registros "Hombre" y "Mujer" ya que esos son valores que espera
el chart en caso de que esos valores no los tenga no seran considerados y por lo tanto el chart mostrara porcentajes en 0.


### Notas para el desarrollador

Dentro del archivo viz.py existe una clase llamada DivergingViz, el cual contiene funciones dentro del backend que realiza la consulta SQL y retorna los datos en formato JSON para ser usados dentro del frontend.

Diverging.jsx contiene un componente en React el cual se encarga de tomar los datos enviados por el backend y renderiza los resultados

To do:
* Corregir Bug de Responsive
* Agregar/Corregir funcionalidad para ser un chart  genérico y poder enviar su solicitud de agregarlo a la comunidad de Superset.








