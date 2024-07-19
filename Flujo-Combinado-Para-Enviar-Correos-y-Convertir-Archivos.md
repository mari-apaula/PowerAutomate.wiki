# Flujo para enviar correos y convertir archivos de Word a Pdf:

## Descripción:
Este flujo funciona cada vez que se modifica un archivo dentro de la carpeta especificada en el desencadenador del flujo, en este caso un valor dentro de un Excel. Después se filtran las filas de este archivo Excel según el valor de una columna; este filtro se hace para 3 valores diferentes, es decir se hacen 3 filtros. Y finalmente para cada conjunto de filas filtradas se realizan diferentes acciones, cada una de ellas culminan enviando un correo notificando de una acción según el valor correspondiente, y modificando los valores de otras columnas para dar por plasmar que la acción a terminado.

![imagen_flujo](https://github.com/santyago0/imgs_powerautomate/blob/main/imagenes/cap_9.png)

## Funcionamiento:
Primero especificamos la carpeta en dónde se van a detectar los cambios dentro de nuestro desencadenador.

![imagen_flujo](https://github.com/santyago0/imgs_powerautomate/blob/main/imagenes/cap_10.png)

Después hacemos el filtro de las filas, en este caso tomamos la columna ***Estatus_revisión_plan*** del documento de Excel en el cual vamos a trabajar para realizar los filtros según los valor que hay en esta columna, los cuales son, **1**, **2** o **3**.