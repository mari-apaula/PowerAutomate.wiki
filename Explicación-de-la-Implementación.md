Aquí se va a realizar una explicación de que colocar en cada uno de los parámetros de las acciones del flujo con el que se va a trabajar:
https://github.com/mari-apaula/PowerAutomate/wiki/Flujo-Combinado-Para-Enviar-Correos-y-Convertir-Archivos

## Desencadenador
El desencadenador se llama *Cuando se modifica un archivo (solo propiedades)*, es una de las acciones que pertenecen a **OneDrive for Business**. Este apartado tiene un parámetro que es obligatorio de rellenar, y otros dos que se encuentran en el apartado de *parámetros avanzados* que los podemos descartar si queremos, si especificamos uno de los parámetros avanzados.
### Parámetros:
- **Carpeta:** En este parámetro le debemos especificar la carpeta dentro de nuestro OneDrive en la cual queremos que se aplique el flujo, y dónde se encuentre nuestro documento de Excel, ya que queremos detectar los cambios que se realizan en este documento.
- **Incluir Las Subcarpetas:** A este parámetro le ponemos la opción de `No`, ya que solo queremos que el flujo detecte cambios en la carpeta especificada.

![Captura de pantalla 2024-07-24 174920](https://github.com/user-attachments/assets/523b450b-2e18-42d8-a2a5-925b4c4487e4)

## Acciones de filtro
Las siguientes acciones dentro de nuestro flujo se llaman *Enumerar las filas de una tabla*, pertenecen a las acciones de **Excel Online (Business)**. Estas son las acciones de filtro que nos van a permitir filtrar las filas dependiendo del valor que tiene la columna de **Estatus_revisión_plan**. Los filtros que se realizan son con los valores de  **1**, **2** y **3**. Para diferenciar los 3 diferentes filtros que hacemos el nombre dentro de Power Automate se cambia enumerándolos empezando con el 1 en adelante dependiendo del número de acciones del mismo tipo tengamos.

De igual manera tenemos parámetros obligatorios de rellenar y parámetros avanzados.
### Parámetros:
- **Ubicación:** En este parámetro se nos despliegan, varias opciones a elegir, si tenemos cuenta de OneDrive debemos elegir la opción de **OneDrive for Business**. También está la opción de trabajar con SharePoints, en este parámetro podemos elegir nuestro SharePoint.
- **Biblioteca De Documentos:** Como estamos trabajando con una cuenta con OneDrive, debemos elegir la única opción que se nos despliega que es la de **OneDrive**.
- **Archivo:** Aquí debemos seleccionas el documento de Excel con el que vamos a trabajar, que debería estar en la carpeta que especificamos en el desencadenador.
- **Tabla:** Dentro de este parámetro debemos seleccionar la tabla con la que vamos a trabajar. Al elegir el documento de Excel en el parámetro anterior nos debe aparecer la o las tablas que tengamos dentro de nuestro documento, si dentro de del Excel no le dimos a ninguna tabla el formato de tabla, no nos aparecerá ninguna. [Dar formato de tabla](https://github.com/mari-apaula/PowerAutomate/wiki/Cambios-Considerados-para-Aplicar-al-Excel#dar-formato-de-tabla)
- **Consulta De Filtro** Este es un parámetro avanzado que es esencial, ya que aquí vamos a colocar, de manera explicita, la condición de consulta. Por este motivo necesitamos que el nombre de la columna por la que vamos a realizar el filtro no tenga ningún espacio en blanco. La expresión dependerá del valor que queramos filtrar, en este caso son tres filtros, entonces debemos colocar lo siguiente en las tres acciones de *Enumerar las filas de una tabla*
    1. **Enumerar las filas de una tabla:** `Estatus_revisión_plan eq 1`
    2. **Enumerar las filas de una tabla 1:** `Estatus_revisión_plan eq 2`
    3. **Enumerar las filas de una tabla 2:** `Estatus_revisión_plan eq 3`

![Captura de pantalla 2024-07-24 182428](https://github.com/user-attachments/assets/18fa8dd5-f527-445b-b75a-b52b6b9607cf)

Antes de continuar con las demás acciones es necesario abrir un paréntesis para explicar algo muy importante, que tiene que ver con  los parámetros dentro de las acciones del flujo. Ciertos parámetros dentro de las acciones nos deja añadir datos que hacen referencia a pasos anteriores, y también de insertar expresiones o funciones que nos ofrece Power Automate, estas últimas dentro del flujo no las vamos a utilizar.

Para seleccionar esta opción debemos seleccionar el parámetro nos debe de aparecer en azul, el símbolos de un rayo (🗲), el cuál corresponde para seleccionar datos de pasos anteriores; y el de una función matemática ($fx$), para las expresiones o funciones.

![Captura de pantalla 2024-07-24 200204](https://github.com/user-attachments/assets/17fb91cc-cc0f-4fb9-a66c-19ddece23c94)

