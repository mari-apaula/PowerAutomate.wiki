# Ejemplo 1: Lectura de carpetas con desencadenador OneDrive

## Imagen 1
![Flujo 1](https://drive.google.com/uc?export=view&id=196SfgHb0NLwswhIcAVwj45Seu040TwwP)

### Descripción
1. **Disparador: "Cuando se modifica un archivo"**:
   - El flujo se inicia cuando se modifica un archivo en una ubicación específica.
2. **Acción: "Mostrar los archivos de la carpeta raíz"**:
   - El flujo obtiene la lista de archivos en la carpeta raíz.
3. **Acción: "Inicializar variable"**:
   - Se inicializa una variable, aunque no se especifica su tipo ni su valor inicial.

## Imagen 2
![Flujo 2](https://drive.google.com/uc?export=view&id=1UBCpwDsFADm43ZEvJWRX6hqQQnO42JuF)

### Descripción
1. **"Aplicar a cada uno"**:
   - Se itera sobre una colección de elementos.
2. **Condición**:
   - Se evalúa una condición (True o False).
   - **Rama True**:
     - **Mostrar los archivos de la carpeta**: Se listan los archivos de una carpeta.
     - **Para cada (For each)**:
       - **Redactar**: Podría ser una acción para redactar un correo o algún otro contenido.
       - **Establecer variable**: Se actualiza el valor de una variable.
   - **Rama False**:
     - No hay acciones especificadas.

## Imagen 3
![Flujo 3](https://drive.google.com/uc?export=view&id=1gdufBnymJFtkEajUY6BTo67SqGQTo9pI)

### Descripción
1. **Enviar correo electrónico (V2)**:
   - Se envía un correo electrónico.

## Observaciones Generales

1. **Disparador de Evento**:
   - El flujo se inicia correctamente con un disparador basado en la modificación de un archivo.

2. **Operaciones de Carpeta**:
   - Se están listando archivos tanto en la carpeta raíz como en otra carpeta específica. Asegúrate de que estás accediendo a las carpetas correctas y de que tienes los permisos necesarios.

3. **Manejo de Variables**:
   - Inicializas y estableces variables en diferentes puntos del flujo. Verifica que las variables estén correctamente definidas y que su uso sea consistente a lo largo del flujo.

4. **Condiciones y Bucles**:
   - Utilizas una condición para ramificar el flujo y un bucle para iterar sobre una colección. Asegúrate de que la condición esté correctamente formulada y de que el bucle procese todos los elementos esperados.

5. **Acciones de Comunicación**:
   - Finalizas el flujo enviando un correo electrónico, lo cual es útil para notificaciones. Verifica que los detalles del correo (como destinatarios, asunto y cuerpo) estén correctamente configurados.

6. **Errores Potenciales**:
   - Asegúrate de manejar posibles errores o excepciones en caso de que alguna acción falle (por ejemplo, manejo de errores en el acceso a archivos o en el envío de correos).
