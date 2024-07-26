# Descripción del Flujo de Trabajo
Para la ejecución del siguiente flujo debemos tener en cuenta algunas consideraciones previas:
1. Debemos contar con una cuenta en OneDrive, en la cual podremos crear una carpeta padre donde crearemos las carpetas, en nuestro caso y para términos prácticos, decidimos crear la carpeta TI

![Flujo 8](https://drive.google.com/uc?export=view&id=1Rnb5mSmfg3EAxh2AFhBDgHyZ8_JPPd6p)

2. Nuestro archivo Excel a analizar, debe estar cargado previamente tambiénn

![Flujo 15](https://drive.google.com/uc?export=view&id=1hKSUJKBgSNkpqJV0Oby6uoVoNEfBkmGL)

3. Una vez creada podremos continuar con el proceso de creación del flujo en la plataforma Power Automate, nos ubicaremos en la pestaña llamada "Mis flujos"
 
![Flujo 9](https://drive.google.com/uc?export=view&id=1bm5jH3GmdwUD2SpzBO7YrLJhEx4hjpTW)

4. Una vez aquí, procederemos a crear un flujo en la pestaña "Nuevo Flujo", y en las opciones que se nos despliegan, usaremos la llamada "Flujo de nube instantánea"

![Flujo 11](https://drive.google.com/uc?export=view&id=1mqdx4mN1B4aaOMdj4zTSkzjt5dNxWH4U)

5. Procederemos a nombrar a nuestro flujo, en la imagen se muestra como "Flujo_Creacion_Carpetas", usaremos el desencadenador "Desencadenar un flujo manualmente" y procederemos a Crear nuestro flujo

![Flujo 12](https://drive.google.com/uc?export=view&id=1bnKAt0QFlOOABw_b-hdZNxKayjstjNrK)

## Creación de flujo
### Paso 1

![Flujo 13](https://drive.google.com/uc?export=view&id=1PM5yjqv4NWZWom8vZhD2k_s9OOYU3ygf)

### Observaciones:
- **Disparador**: "Desencadenar un flujo manualmente", este desencadenador se agregará automáticamente. 
- **Acción**: "Enumerar las filas de una tabla", nos brindara el número de asignaturas que existen en el documento.

![Flujo 14](https://drive.google.com/uc?export=view&id=1kzOus9pRvLgAw2iYFfsg9GG8KNn9dPZC)

- **Nota**: Debemos revisar nuestra conexión con Onedrive
- **Acción**: "Inicializar variable", nos servirá para el numero de carpetas que deseamos crear.

![Flujo 16](https://drive.google.com/uc?export=view&id=11PTVzNwDeg3Ml0OQ0SQjji6acar7UoDR)

- **Nota**: Como podemos observar en la opción de contenido dinámico se nos permite usar la opción "body/value" de Excel.

## Paso 2

![Flujo 17](https://drive.google.com/uc?export=view&id=1wq9xHrwydkbRxQ-6fHsukmz90HsXFnwe)

### Observaciones:
- **Aplicar a cada uno**: Esta sección itera sobre un conjunto de elementos y realiza las siguientes acciones:
  - **Acción 1**: "Crear archivo 1".

![Flujo 18](https://drive.google.com/uc?export=view&id=1ixP1yPaQQxOeriAzfHfuacHI_aEip97f)

  - **Acción 2**: "Obtener contenido de archivo".

![Flujo 19](https://drive.google.com/uc?export=view&id=11TZtD64N2_oguVHZGMtFvlsGUBHhR60R)

- **Nota**: Tomamos muy en cuenta el contenido dinámico que nos proporciona la herramienta

  - **Acción 3**: "Crear archivo".

![Flujo 20](https://drive.google.com/uc?export=view&id=1DukMx7tZx1gY4lMTd5mSKcYmqbNcc3mh)

- **Nota**: Debemos tomar mucha atención a la dirección del sitio que en este caso es nuestro OneDrive, ademas, debemos utilizar correctamente elc contenido dinámico que nos proporciona la herramienta

  - **Acción 4**: "Eliminar archivo".

![Flujo 21](https://drive.google.com/uc?export=view&id=1C9KMS7KpHoouDd1sXlR4cEpsH7L7MrTd)

## Nota
Debemos tomar en cuenta que, debido a la gran cantidad de asignaturas que existen, el flujo tomara un tiempo en ejecutarse, ya que, es un programa ejecutado en la nube.
