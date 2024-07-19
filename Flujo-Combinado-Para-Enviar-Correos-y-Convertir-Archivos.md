# Flujo para enviar correos y convertir archivos de Word a Pdf:

## Descripción:
Este flujo funciona cada vez que se modifica un archivo dentro de la carpeta especificada en el desencadenador del flujo, en este caso un valor dentro de un Excel. Después se filtran las filas de este archivo Excel según el valor de una columna; este filtro se hace para 3 valores diferentes, es decir se hacen 3 filtros. Y finalmente para cada conjunto de filas filtradas se realizan diferentes acciones, cada una de ellas culminan enviando un correo notificando de una acción según el valor correspondiente, y modificando los valores de otras columnas para reflejar que la acción a terminado.

![imagen_flujo](https://github.com/santyago0/imgs_powerautomate/blob/main/imagenes/cap_9.png)

## Funcionamiento:
Primero especificamos la carpeta en dónde se van a detectar los cambios dentro de nuestro desencadenador.

![imagen_desencadenador](https://github.com/santyago0/imgs_powerautomate/blob/main/imagenes/cap_10.png)

Después hacemos el filtro de las filas, en este caso tomamos la columna ***Estatus_revisión_plan*** del documento de Excel en el cual vamos a trabajar para realizar los filtros según los valor que hay en esta columna, los cuales son pueden ser, **0**, **1**, **2** o **3**. Para este flujo solo trabajamos con los 3 últimos.

![imagen_filtro](https://github.com/santyago0/imgs_powerautomate/blob/main/imagenes/cap_11.png)

Para el primer caso, vamos a enviar un correo si el número de la columna ***Estatus_revisión_plan***, es **1**, y otra columna de control tiene el valor de ***Pendiente***, esto para controlar que no se envíen correos siempre que se ejecute el flujo. Otro paso para controlar esto, una vez enviado el correo, inmediatamente después modificamos la columna de ***Control***, para que ponga, ***Enviado***, y así reflejar que se ha completado la acción.

- Condición de control:

![imagen_correo](https://github.com/santyago0/imgs_powerautomate/blob/main/imagenes/cap_12.png)

- Enviar correo:

![imagen_correo](https://github.com/santyago0/imgs_powerautomate/blob/main/imagenes/cap_13.png)

- Actualizar valor de columna ***Control***:

![imagen_correo](https://github.com/santyago0/imgs_powerautomate/blob/main/imagenes/cap_14.png)

Para el segundo caso, es parecido al primero, vamos a enviar un correo si el número de la columna ***Estatus_revisión_plan***, es **2**, y la columna de ***Control*** tiene el valor de ***Enviado***. Y el último paso es modificar la columna de ***Control***, para que ponga, ***Revisado***, y así reflejar que se ha completado la acción.

- Condición de control:

![imagen_correo](https://github.com/santyago0/imgs_powerautomate/blob/main/imagenes/cap_15.png)

- Enviar correo:

![imagen_correo](https://github.com/santyago0/imgs_powerautomate/blob/main/imagenes/cap_16.png)

- Actualizar valor de columna ***Control***:

![imagen_correo](https://github.com/santyago0/imgs_powerautomate/blob/main/imagenes/cap_17.png)