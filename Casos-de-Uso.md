## Diagrama de Casos de Uso
![Diagrama de Casos de Uso|12X12](https://github.com/juliomejia97/TuriStar/blob/main/images/Casos%20de%20Uso%20Turistar-Diagrama%20CU.png)

## Especificación de Requisitos
|**Caso de uso**|Registrarse|
| :-: | - |
|**Descripción**|El sistema le permite al usuario registrarse a la aplicación Turistar|
|**Actores**|Visitante|
|**Precondiciones**|NA|
|**Flujo General**|
|**1**|El usuario da clic al botón de “Registrarse” en la landing page del sistema Turistar|
|**2**|El sistema le solicita al usuario el nombre, el correo electrónico, contraseña|
|**3**|El sistema verifica la información suministrada|
|**4**|Una vez la información es correcta el sistema le confirma el registro al usuario|
|**Flujo de excepción**|
|**Contraseña inválida** |
|**3.1**|El sistema identifica si hay un error en la contraseña (mínimo 8 caracteres, contiene mayúsculas y minúsculas)|
|**3.2**|El sistema muestra un mensaje de error por contraseña invalida|
|**3.3**|El sistema vuelve al paso 2 del Flujo General|
|**Usuario existente**|
|**3.1**|El sistema identifica que el correo electrónico ingresado está asociado a una cuenta ya existente.|
|**3.2** |El sistema muestra un mensaje de error de usuario ya existente|
|**3.3**|El sistema vuelve al paso 2 del Flujo General|
|**Correo electrónico invalido**|
|**3.1**|El sistema identifica si hay algún error, tales como, no contiene @, dominios válidos, el nombre del correo no está vacío.|
|**3.2**|El sistema muestra un mensaje de error que el correo electrónico es invalido.|
|**3.3**|El sistema vuelve al paso 2 del Flujo General|
|**Postcondiciones**|El usuario inicia sesión de forma automática|