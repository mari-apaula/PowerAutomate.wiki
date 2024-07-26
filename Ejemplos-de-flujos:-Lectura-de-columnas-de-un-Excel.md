# Flujo de Power Automate para Enumerar Filas de una Tabla y Enviar Correo

Debemos seguir los siguientes pasos:

1. Procederemos a crear un flujo en la pestaña "Nuevo Flujo", y en las opciones que se nos despliegan, usaremos la llamada "Flujo de nube instantánea"

![Flujo 11](https://drive.google.com/uc?export=view&id=1mqdx4mN1B4aaOMdj4zTSkzjt5dNxWH4U)

2. Crearemos un flujo llamado "Enum_Filas_Excel" y que si desencadenador sea "Desencadenar un flujo manualmente"

![Flujo 36](https://drive.google.com/uc?export=view&id=1u7bt_pEXTHtfbF98LVwo_ksBIgkIT4Xz)

# Procedimiento de creación
## Flujo completo

![Eliminar Duplicados](https://drive.google.com/uc?export=view&id=1ote7wvKOhNmgmocU1gf8M3SpXHuME2Ic)


Este flujo de Power Automate tiene como objetivo enumerar las filas de una tabla en un archivo Excel y enviar los valores concatenados por correo electrónico.

## Descripción del Flujo

El flujo se desencadena manualmente y realiza las siguientes acciones:

1. Inicializa una variable para almacenar los valores concatenados.
2. Lee las filas de una tabla en un archivo Excel.
3. Itera sobre cada fila y concatena los valores en la variable.
4. Envía un correo electrónico con los valores concatenados.

## Configuración del Flujo

### 1. Desencadenar un Flujo Manualmente

Esta es la acción inicial que desencadena el flujo.

### 2. Inicializar Variable

- **Nombre**: `lista_asignaturas`
- **Tipo**: `String`
- **Valor Inicial**: (vacío)

![Flujo 2](https://drive.google.com/uc?export=view&id=1zjwQ8kDbigi4UlKrDLIA9xOMKAHr8bNC)

### 3. Enumerar las Filas de una Tabla

- **Ubicación**: `OneDrive for Business`
- **Biblioteca de Documentos**: `OneDrive`
- **Archivo**: `/Asignaturas Tecnologías de la Información.xlsx`
- **Tabla**: `Asignatura`

![Flujo 3](https://drive.google.com/uc?export=view&id=1mKUGcUVo4A6DVL155pvMJHFEflk7a50u)

### 4. Aplicar a Cada Uno

- **Select an output from previous steps**: `body/value`

![Flujo 4](https://drive.google.com/uc?export=view&id=1a-gWCQQsHkZkFG4a8saovJB7SQsH0IPm)

### 5. Redactar

- **Entradas**: `concat(variables('lista_asignaturas'), item()?['ASIGNATURA'], ', ')`

![Flujo 5](https://drive.google.com/uc?export=view&id=1s7rNTEpOc8b-WCaJlz4yoEfoi--2jBYq)

### 6. Establecer Variable

- **Nombre**: `lista_asignaturas`
- **Valor**: Salidas de la acción "Redactar"

![Flujo 6](https://drive.google.com/uc?export=view&id=1F6JbL-bchDHgYUzvrZCFX64FfPeZI7l2)

### 7. Enviar un Correo Electrónico (V2)

- **Para**: `tu_correo@example.com`
- **Asunto**: `Prueba`
- **Cuerpo**: `@{variables('lista_asignaturas')}`

![Flujo 7](https://drive.google.com/uc?export=view&id=12oTt-a5GKPP6P2MX55JSQ0OuN8y38cUl)


## Resultado

El flujo concatenará los valores de la columna `ASIGNATURA` en el archivo Excel y enviará un correo electrónico con estos valores.

### Ejemplo de Correo Electrónico

![Flujo 1](https://drive.google.com/uc?export=view&id=1nsxUaGoD5HTsH6l7hha74Xwa-UvI4f6L)


## Notas

- Asegúrate de que los nombres de las columnas en el archivo Excel coincidan con los utilizados en el flujo.
- Verifica las conexiones y permisos necesarios para acceder al archivo Excel en OneDrive.

Con estos pasos, deberías tener un flujo que enumere las filas de una tabla en un archivo Excel y envíe los valores concatenados por correo electrónico.

# Flujo de Power Automate para Filtrar Filas Duplicadas de una Tabla y Enviar Correo

![Flujo 2](https://drive.google.com/uc?export=view&id=1DJcNAPkcsMEqAk_cwz92iO6GNAgB-ZWK)
![Flujo 3](https://drive.google.com/uc?export=view&id=1kBbRju_Jw_7GwTxIRg7ud-WwOLk5MY6A)

## Eliminación de Duplicados

Para eliminar duplicados en la lista de asignaturas, añadimos una condición adicional antes de concatenar y establecer la variable. 

### 1. Inicializar Variable Adicional

- **Nombre**: `texto_asignatura`
- **Tipo**: `String`
- **Valor Inicial**: (vacío)

![Flujo 4](https://drive.google.com/uc?export=view&id=1lZHsWHFFGvnUPciOvBlnCNWqkE8XZuq8)

### 2. Aplicar a Cada Uno

- **Select an output from previous steps**: `body/value`

![Flujo 5](https://drive.google.com/uc?export=view&id=1I04Ddx8CoeDhIvmTV7zhg3hDQLDdLQ9r)

### 3. Condición

- **Expresión de Condición**: 
  - `ASIGNATURA` does not contain `texto_asignatura`

![Flujo 6](https://drive.google.com/uc?export=view&id=1witJ-j7aKXXHYXncRamA8JJ3NQ8OzgGl)

### 4. Redactar

- **Entradas**: `concat(variables('lista_asignaturas'), item()?['ASIGNATURA'], ', ')`

![Flujo 5](https://drive.google.com/uc?export=view&id=1s7rNTEpOc8b-WCaJlz4yoEfoi--2jBYq)

### 5. Establecer Variable

- **Nombre**: `lista_asignaturas`
- **Valor**: Salidas de la acción "Redactar"

![Flujo 7](https://drive.google.com/uc?export=view&id=1BHEHHlDwkCVFn8bX1fPspzFIHZsaLhKc)

## Resultado

El flujo concatenará los valores de la columna `ASIGNATURA` en el archivo Excel, eliminará duplicados y enviará un correo electrónico con estos valores.

### Ejemplo de Correo Electrónico

