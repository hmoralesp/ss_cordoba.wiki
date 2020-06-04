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



