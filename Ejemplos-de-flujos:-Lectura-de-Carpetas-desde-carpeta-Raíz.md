# Ejemplo 1: Lectura de carpetas con desencadenador OneDrive

## Imagen 1
![Flujo 1](https://drive.google.com/uc?export=view&id=196SfgHb0NLwswhIcAVwj45Seu040TwwP)
![Imagen 1](https://drive.google.com/file/d/1q06QQ_jyfjmL8kSKHIDgQN_cvCvrDdqQ/view?usp=sharing)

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

# Ejemplo 2: Lectura de carpetas con desencadenador SharePoint 

# Descripción del Flujo de Trabajo

## Imagen 1
![Flujo 1](https://drive.google.com/uc?export=view&id=1q06QQ_jyfjmL8kSKHIDgQN_cvCvrDdqQ)

### Observaciones:
- **Disparador**: La acción inicial está configurada para activarse "Cuando se crea o se modifica un archivo en una carpeta (en desuso)" en SharePoint.
- **Acción 1**: "Mostrar los archivos de la carpeta raíz".
- **Acción 2**: "Inicializar variable".

## Imagen 2
![Flujo 1](https://drive.google.com/uc?export=view&id=1rdtaymuP9NzmQ1COyudTticwSzKt4uv0)

### Observaciones:
- **Condición**: Hay una condición que bifurca el flujo en dos ramas (True y False).
- **Rama True**:
  - **Acción 1**: "Mostrar los archivos de la carpeta".
  - **Acción 2**: Un bucle "For each" que incluye:
    - **Subacción 1**: "Redactar".
    - **Subacción 2**: "Establecer variable".
- **Rama False**: No hay acciones definidas en la imagen para esta rama.

## Imagen 3
![Flujo 1](https://drive.google.com/uc?export=view&id=1JJrOzDNzAdMUa0zBj02Voi8kZStwdI6d)

### Observaciones:
- **Acción**: "Enviar correo electrónico (V2)".

## Interpretación del Flujo:

- **Inicio**: El flujo comienza con un disparador que detecta la creación o modificación de un archivo en una carpeta de SharePoint.
- **Listar Archivos**: Luego, se muestra el contenido de la carpeta raíz.
- **Inicializar Variable**: Se inicializa una variable que probablemente se use más adelante en el flujo.
- **Condición**: Se evalúa una condición (aunque no está clara en las imágenes cuál es esa condición).
  - **Si la condición es True**:
    - Se listan los archivos de la carpeta.
    - Se itera sobre cada archivo con un bucle "For each", donde se realizan dos acciones: redactar (posiblemente el contenido del correo) y establecer una variable.
  - **Si la condición es False**: No hay acciones definidas en la rama False según la imagen.
- **Correo Electrónico**: Finalmente, se envía un correo electrónico.

Parece ser un flujo de trabajo en una plataforma de automatización (probablemente Microsoft Power Automate), diseñado para manejar archivos en una carpeta de SharePoint y enviar notificaciones por correo electrónico basadas en ciertas condiciones.

Nota: La mejor opción de uso es SherePoint pero contiene un problema, solo se puede usar si contamos con la dirección respectiva, sino, no funcionara.