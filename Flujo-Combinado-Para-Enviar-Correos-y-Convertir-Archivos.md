# Flujo para enviar correos y convertir archivos de Word a Pdf:

## Descripción:
Este flujo funciona cada vez que se modifica un archivo dentro de la carpeta especificada en el desencadenador del flujo, en este caso un valor dentro de un Excel. Después se filtran las filas de este archivo Excel según el valor de una columna; este filtro se hace para 3 valores diferentes, es decir se hacen 3 filtros. Y finalmente para cada conjunto de filas filtradas se realizan diferentes acciones, cada una de ellas culminan enviando un correo notificando de una acción según el valor correspondiente, y modificando los valores de otras columnas para dar por plasmar que la acción a terminado.

## Funcionamiento:
