## :globe_with_meridians: Diagrama de Casos de Uso :globe_with_meridians:
![Diagrama de Casos de Uso|12X12](https://github.com/juliomejia97/TuriStar/blob/main/images/Casos%20de%20Uso%20Turistar-Diagrama%20CU.png)

## :bookmark_tabs: Especificación de Requisitos:bookmark_tabs:


[1. Registrarse](https://github.com/juliomejia97/TuriStar/wiki/Casos-de-Uso#registrarse)\
[2. Comparar Tour](https://github.com/juliomejia97/TuriStar/wiki/Casos-de-Uso#comparar-tour)\
[3. Comparar Tour por Características](https://github.com/juliomejia97/TuriStar/wiki/Casos-de-Uso#consultar-tour-por-caracter%C3%ADsticas)\
[4. Detallar Tour](https://github.com/juliomejia97/TuriStar/wiki/Casos-de-Uso#detallar-tour)\
[5. Gestionar Ciudades](https://github.com/juliomejia97/TuriStar/wiki/Casos-de-Uso#gestionar-ciudades)\
[6. Crear Reserva de Plan de Hotel](https://github.com/juliomejia97/TuriStar/wiki/Casos-de-Uso#crear-reserva-de-plan-hotel)\
[7. Consultar Reservas](https://github.com/juliomejia97/TuriStar/wiki/Casos-de-Uso#consultar-reservas)\
[8. Cancelar Reservas](https://github.com/juliomejia97/TuriStar/wiki/Casos-de-Uso#cancelar-reserva)\
[9. Gestionar Planes de Hotel](https://github.com/juliomejia97/TuriStar/wiki/Casos-de-Uso#gestionar-planes-de-hotel)\
[10. Iniciar Sesión](https://github.com/juliomejia97/TuriStar/wiki/Casos-de-Uso#iniciar-sesi%C3%B3n) \
[11. Cerrar Sesión](https://github.com/juliomejia97/TuriStar/wiki/Casos-de-Uso#cerrar-sesi%C3%B3n) \
[12. Reservar Tour](https://github.com/juliomejia97/TuriStar/wiki/Casos-de-Uso#reservar-tour)\
[13. Gestionar Sitio Turístico](https://github.com/juliomejia97/TuriStar/wiki/Casos-de-Uso#gestionar-sitio-tur%C3%ADstico)\
[14. Notificador Administrador](https://github.com/juliomejia97/TuriStar/wiki/Casos-de-Uso#notificar-administrador)\
[15. Revisar Resevas](https://github.com/juliomejia97/TuriStar/wiki/Casos-de-Uso#revisar-reservas) \
[16. Recomendar Plan de Hotel](https://github.com/juliomejia97/TuriStar/wiki/Casos-de-Uso#recomendar-planes-de-hoteles)

### Registrarse

|**Caso de uso**|Registrarse|
| :-: | :-: |
|**Descripción**|El sistema le permite al usuario registrarse a la aplicación Turistar|
|**Actores**|Visitante|
|**Precondiciones**|NA|
||**Flujo General**|
|**1**|El usuario da clic al botón de “Registrarse” en la landing page del sistema Turistar|
|**2**|El sistema le solicita al usuario el nombre, el correo electrónico, contraseña|
|**3**|El sistema verifica la información suministrada|
|**4**|Una vez la información es correcta el sistema le confirma el registro al usuario|
||**Flujo de excepción**|
| |**Contraseña inválida**|
|**3.1**|El sistema identifica si hay un error en la contraseña (mínimo 8 caracteres, contiene mayúsculas y minúsculas)|
|**3.2**|El sistema muestra un mensaje de error por contraseña invalida|
|**3.3**|El sistema vuelve al paso 2 del Flujo General|
||**Usuario existente**|
|**3.1**|El sistema identifica que el correo electrónico ingresado está asociado a una cuenta ya existente.|
|**3.2** |El sistema muestra un mensaje de error de usuario ya existente|
|**3.3**|El sistema vuelve al paso 2 del Flujo General|
||**Correo electrónico invalido**|
|**3.1**|El sistema identifica si hay algún error, tales como, no contiene @, dominios válidos, el nombre del correo no está vacío.|
|**3.2**|El sistema muestra un mensaje de error que el correo electrónico es invalido.|
|**3.3**|El sistema vuelve al paso 2 del Flujo General|
|**Postcondiciones**|El usuario inicia sesión de forma automática|

### Comparar Tour

|**Caso de uso**|**Comparar tour**|
| :-: | :-: |
|**Descripción**|El sistema debe permitir al usuario comparar dos toures mostrando a lado y lado las características de cada uno y permitiendo escoger uno de los dos para continuar a la compra|
|**Actores**|Visitante, Usuario|
|**Precondiciones**|Deben existir toures para comparar|
||**Flujo General**|
|**1**|El usuario ingresa al detalle de un tour|
|**2**|El usuario da a la opción de “Comparar”|
|**3**|El sistema despliega una lista con otros toures de los cuales permite escoger uno |
|**4**|El usuario escoge un tour|
|**5**|El sistema muestra los dos toures a lado y lado permitiendo seguir a compra de uno de los dos|
||**Flujo de excepción**|
|                     |**Cambio de tour a comparar**|
|**1**|El usuario da a la opción “Comparar con otro tour”|
|**2**|Vuelve al punto 3 del Flujo General|
|**Postcondiciones**|NA|

### Consultar tour por características

|**Caso de uso**|Consultar tour por características|
| :-: | :-: |
|**Descripción**|El sistema permite buscar toures a partir de características como (Fecha-Nombre-Precio-Ciudad-Cantidad personas)|
|**Actores**|Usuario-Visitante|
|**Precondiciones**|NA|
||**Flujo General**|
|**1**|El usuario ingresa a la pantalla de búsquedas|
|**2**|El usuario escoge diferentes parámetros que sirvan como filtro para mostrar diferentes torues|
|**3**|El sistema despliega una lista con los toures que cumplan las características|
|**4**|El usuario escoge un tour y continua al CU Detallar tour|
||**Flujo de excepción**|
||**No hay resultados de búsqueda**|
|**3.1**|El sistema no encuentra tours que cumplan con los criteríos de búsqueda|
|**3.2**|El sistema muestra en pantalla el mensaje “No hay resultados de búsqueda”|
|**3.3**|El sistema vuelve al paso 2 del Flujo General|
|**Postcondiciones**|NA|

### Detallar tour

|**Caso de uso**|**Detallar tour**|
| :-: | :-: |
|**Descripción**|El sistema debe mostrar el detalle de un tour escogido, mostrando planes de hoteles y de tiquetes como opciones a añadir|
|**Actores**|Usuario-Visitante|
|**Precondiciones**|Debe seleccionar un tour en específico para detallar|
||**Flujo General**|
|**1**|El usuario ingresa a la opción “Detallar tour”|
|**2**|El sistema muestra el detalle de un tour con toda su información realizando el proceso del CU Recomendar plan hoteles y permitiendo ir al CU Comparar tour o Reservar Tour|
||**Flujo de excepción**|
|**Postcondiciones**|NA|

### Gestionar Hoteles

|**Caso de uso**|Gestionar Hoteles|
| :-: | :-: |
|**Descripción**|El sistema le permite al Administrador actualizar los hoteles por ciudad que ofertarán planes de hotel.|
|**Actores**|Administrador|
|**Precondiciones**|El usuario administrador debe estar loggeado|
||**Flujo General**|
|**1**|El usuario Administrador da clic al botón gestionar hoteles|
|**2**|El sistema le muestra al usuario Administrador los hoteles por ciudad que se encuentran almacenados|
|**3**|El usuario Administrador selecciona una de los hoteles a actualizar|
|**4**|El sistema valida los cambios efectuados por el usuario Administrador|
|**5**|El sistema le muestra un mensaje al usuario Administrador que su actualización ha sido existosa|
||**Flujo de excepción**|
||**Nombre de Ciudad invalido**|
|**3.1**|El sistema verifica en una base de datos externa que el hotel escrita por el usuario Administrador si existe|
|**3.2**|El sistema notifica al usuario que el hotel suministrado no existe.|
|**3.3**|Vuelve al paso 3 del Flujo General|
||**Nombre del hotel vacío**|
|**3.1**|El sistema verifica si el nombre del hotel está vacío|
|**3.2**|El sistema notifica al usuario Administrador que el nombre del hotel está vacío|
|**3.3**|Vuelve al paso 3 del Flujo General|
||**Dirección del Hotel Vacía**|
|**3.1**|El sistema verifica si la dirección del hotel está vacío|
|**3.2**|El sistema notifica al usuario Administrador que la dirección del hotel está vacío|
|**3.3**|Vuelve al paso 3 del Flujo General|
||**Número de estrellas del Hotel no validas**|
|**3.1**|El sistema verifica si el número de estrellas del hotel es mayor a 0 y menor que 5|
|**3.2**|El sistema notifica al usuario Administrador que el número de estrellas del hotel no es válido|
|**3.3**|Vuelve al paso 3 del Flujo General|
|**Postcondiciones**|EL hotel se ha actualizado|

### Crear reserva de plan hotel

|**Caso de uso**|Crear reserva de plan hotel|
| :-: | :-: |
|**Descripción**|Un usuario reserva un plan de hotel para ir a visitar una ciudad solo o en compañía de otras personas.|
|**Actores**|Usuario|
|**Precondiciones**|El sistema debe haber recomendado los planes de hotel al usuario, ver CU “Recomendar plan Hoteles”|
||**Flujo General**|
|**1**|El sistema muestra el listado de planes de hoteles disponibles|
|**2**|El usuario hace clic en el botón “reservar” sobre el plan de hotel que desea reservar|
|**3**|El sistema solicita número de personas, fecha de inicio y fecha de finalización|
|**4**|El sistema verifica la información suministrada|
|**5**|El sistema le solicita al usuario si desea añadir los pasajes de vuelo en su reserva|
|**6**|El usuario escoge la aerolínea con la que desea reservar los pasajes de vuelo|
|**7**|El sistema calcula el precio total de la reserva y le muestra el resumen al usuario|
|**8**|El usuario da clic en reservar|
|**9**|El sistema valida que la reserva se realiza de forma exitosa|
||**Flujo de excepción**|
||**Fecha de finalización inválida**|
|**4.1**|El sistema identifica que la fecha de finalización es menor que la fecha de inicio|
|**4.2**|El sistema muestra un mensaje de error diciendo que la fecha de finalización debe ser mayor que la fecha de inicio|
|**4.3**|El sistema vuelve al paso 3|
||**Fecha de inicio inválida**|
|**4.1**|El sistema identifica que la fecha de inicio es menor que la fecha actual|
|**4.2**|El sistema muestra un mensaje de error diciendo que la fecha de inicio debe ser mayor que la fecha actual|
|**4.3**|El sistema vuelve al paso 3|
||**Pasajes de vuelo no agregados**|
|**5.1**|El usuario no agrega los pasajes de vuelo a su reserva|
|**5.2**|El sistema continua el flujo en el paso 7|
|**Postcondiciones**|Se notifica al administrador que la reserva fue realizada de forma exitosa. Ver CU “Notificar administrador”|

### Consultar Reservas

|**Caso de uso**|**Consultar reservas**|
| :-: | :-: |
|**Descripción**|El usuario consulta información acerca de las reservas que ha realizado|
|**Actores**|Usuario|
|**Precondiciones**|El usuario debe haber iniciado sesión|
||**Flujo General**|
|**1**|El usuario hace clic en perfil|
|**2**|El usuario hace clic en el botón “Reservas”|
|**3**|El sistema recupera la información completa de las reservas realizadas por el usuario|
||**Flujo de excepción**|
||**Sin reservas**|
|**3.1**|El sistema recupera una lista vacía de las reservas|
|**3.2**|El sistema muestra el mensaje en pantalla “No hay reservas”|
|**Postcondiciones**|NA|

### Cancelar Reserva

|**Caso de uso**|**Cancelar reserva**|
| :-: | :-: |
|**Descripción**|El usuario cancela una reserva previamente realizada|
|**Actores**|Usuario|
|**Precondiciones**|El usuario debe tener reservas creadas previamente|
|                     |**Flujo General**|
|**1**|El usuario hace clic en perfil|
|**2**|El usuario hace clic en el botón “Reservas”|
|**3**|El sistema recupera la información completa de las reservas realizadas por el usuario|
|**4**|El usuario da clic en el botón “Cancelar” sobre la reserva que desea eliminar|
|**5**|El sistema verifica la fecha de reservación|
|**6**|El sistema anula la reserva del plan de hotel|
||**Flujo de excepción**|
||**Cancelación inválida**|
|**3.1**|El sistema identifica que la fecha de inicio de la reserva es anterior a la fecha actual|
|**3.2**|El sistema muestra el mensaje en pantalla “No es posible cancelar una reserva ya iniciada”|
|**3.3**|El sistema vuelve al paso 3|
|**Postcondiciones**|Se notifica al administrador que la reserva fue cancelada de forma exitosa. Ver CU “Notificar administrador”.|

### Gestionar Planes de hotel

|**Caso de uso**|**Gestionar Planes de hotel**|
| :-: | :-: |
|**Descripción**|El sistema le permite al Administrador actualizar los planes de hotel del sistema.|
|**Actores**|Administrador|
|**Precondiciones**|El usuario administrador debe estar logueado|
||**Flujo General**|
|**1**|El usuario Administrador da clic al botón gestionar planes de hotel|
|**2**|El sistema le muestra al usuario Administrador los planes de hotel almacenados|
|**3**|El usuario Administrador selecciona uno de los planes de hotel a actualizar|
|**4**|El Administrador actualiza los campos del plan de hotel|
|**5**|El sistema valida los cambios efectuados por el usuario Administrador|
|**6**|El sistema le muestra un mensaje al usuario Administrador que su actualización ha sido exitosa|
||**Flujo de excepción**|
||**Hotel inválido**|
|**3.1**|El sistema identifica que no se especificó un hotel válido para el plan de hotel|
|**3.2**|El sistema muestra un mensaje de error diciendo que el plan de hotel debe estar asociado a un hotel existente|
|**3.3**|El sistema vuelve al paso 3 del Flujo General|
||**Número de personas inválido**|
|**3.1**|El sistema identifica que el número de personas ingresado es menor a 1|
|**3.2**|El sistema muestra un mensaje de error diciendo que al menos debe incluir una persona|
|**3.3**|El sistema vuelve al paso 3 del Flujo General|
||**Precio inválido**|
|**3.1**|El sistema identifica que el precio del plan de hotel es inválido (número negativo o con decimales)|
|**3.2**|El sistema muestra un mensaje de error diciendo que el precio debe ser un entero positivo|
|**3.3**|El sistema vuelve al paso 3 del flujo general|
|**Postcondiciones**|La ciudad se ha actualizado|



### Iniciar Sesión

|**Caso de uso**|Iniciar Sesión|
| :-: | :-: |
|**Descripción**|El sistema le permite al usuario iniciar sesión en la aplicación para acceder a un mayor número de servicios |
|**Actores**|Usuario|
|**Precondiciones**|Estar Registrado en el sistema|
||**Flujo General**|
|**1**|El usuario da clic al botón de “Log In” en la landing page del sistema Turistar|
|**2**|El sistema le solicita al usuario el correo electrónico, contraseña|
|**3**|El usuario ingresa sus credenciales|
|**4**|El sistema autentica las credenciales del usuario|
|**5**|El usuario puede acceder a sus funcionalidades del sistema|
||**Flujo de excepción**|
||**Inicio de sesión en la compra**|
|**1.1**|El sistema le pide al usuario que inicie sesión para realizar una compra.|
|**1.2**|El sistema le solicita al usuario el correo electrónico, contraseña|
|**1.3**|El usuario ingresa sus credenciales|
|**1.4**|El sistema autentica las credenciales del usuario|
|**1.5**|El usuario puede acceder a sus funcionalidades del sistema|
||**Usuario no existe**|
|**4.1**|El sistema identifica que el correo electrónico no está registrado en el sistema|
|**4.2** |El sistema muestra un mensaje de error y solicita verificar el correo ingresado o realizar el registro a la aplicación. |
||**Contraseña equivocada**|
|**4.1**|El sistema identifica que la clave suministrada no es la correcta para el correo.|
|**4.2**|El sistema muestra un mensaje de error pidiendo que la contraseña se ingrese nuevamente.|
|**4.3**|El flujo continúa en el paso 5 una vez el usuario ingresa la contraseña correcta|
|**Postcondiciones**|El usuario tiene acceso a la aplicación|


### Cerrar Sesión

|**Caso de uso**|Cerrar Sesión|
| :-: | :-: |
|**Descripción**|El usuario cierra su sesión del sistema y vuelve al rol de visitante, sin las funcionalidades de compra y gestión de reserva que tiene el usuario  |
|**Actores**|Usuario|
|**Precondiciones**|Tener sesión iniciada.|
||**Flujo General**|
|**1**|El usuario da clic al botón de “Log Out” de la aplicación|
|**2**|El sistema le solicita al usuario confirmar la acción de cerrar sesión.|
|**3**|El usuario confirma la acción|
|**4**|El sistema cierra la sesión del usuario|
|**5**|El sistema lleva al usuario al landing page de la aplicación.|
||**Flujo de excepción**|
||**Cancelar cerrar sesión**|
|**3.1**|El usuario cancela la acción de cerrar sesión|
|**3.2**|El sistema no cierra la sesión y se mantiene en la página en la que se encontraba el usuario|
|**Postcondiciones**|El sistema cierra la sesión del usuario|

### Reservar Tour

|**Caso de uso**|Reservar tour|
| :-: | :-: |
|**Descripción**|El usuario realiza la reserva de un tour específico  |
|**Actores**|Usuario|
|**Precondiciones**|Estar Loggeado en el sistema, haber consultado un tour|
||**Flujo General**|
|**1**|El usuario da clic al botón de “Reservar Tour” en la pantalla de detalles de un Tour|
|**2**|El sistema verifica la información del usuario|
|**3**|El sistema pide al usuario confirmar el método de pago del tour|
|**4**|El usuario confirma el método de pago|
|**5**|El sistema pide confirmar la reserva junto a un resumen de la información del Tour|
|**6**|El usuario confirma la reserva|
|**7**|El sistema reserva el Tour para el usuario|
|**Postcondiciones**|El sistema relaciona la reserva de un Tour a un usuario.|

### Gestionar Sitio Turístico

|**Caso de uso**|**Gestionar Sitio Turístico**|
| :-: | :-: |
|**Descripción**|El sistema le permite al Administrador actualizar los sitios turísticos que se ofrecen|
|**Actores**|Administrador|
|**Precondiciones**|El usuario administrador debe estar loggeado|
||**Flujo General**|
|**1**|El usuario Administrador da clic al botón gestionar Sitios Turísticos por ciudad|
|**2**|El sistema le muestra al usuario Administrador las ciudades que tienen sitios turísticos|
|**3**|El usuario Administrador selecciona una de las ciudades para actualizar algún sitio turístico |
|**4**|El usuario Administrador selecciona el sitio turístico y actualiza información como latitud, longitud y descripción|
|**5**|El sistema valida la información suministrada|
|**6**|El sistema le muestra al usuario un mensaje que el sitio turístico se ha actualizado|
||**Flujo de excepción**|
||**Sitio Túristico Invalido**|
|**5.1**|El sistema verifica que estos datos correspondan a un punto válido de la ciudad|
|**5.2**|El sistema notifica al usuario que los puntos no son válidos.|
|**5.3**|Vuelve al paso 5 del Flujo General|
||**Descripción inválida**|
|**5.1**|El sistema verifica que la descripción del sitio turístico sea válida (no es vacía y no supera los 200 caracteres).|
|**5.2**|El sistema notifica al usuario Administrador que la descripción no es válida.|
|**5.3**|Vuelve al paso 5 del Flujo General|
|**Postcondiciones**|El sitio turístico se ha actualizado|


### Notificar Administrador

|**Caso de uso**|**Notificar Administrador**|
| :-: | :-: |
|**Descripción**|El sistema debe notificar al administrador vía correo electronico en el momento de que se cree o cancele una reserva tanto de |
|**Actores**|Usuario-Administrador-Sistema|
|**Precondiciones**|El usuario debe crear o cancelar una reserva|
||**Flujo General**|
|**1**|El usuario realiza una reserva o cancela una reserva|
|**2**|El sistema envía una notificación vía correo electrónico al usuario administrador mostrando la reserva creada o cancelada|
|**Postcondiciones**|El usuario administrador es notificado exitosamente|


### Revisar reservas

|**Caso de uso**|**Revisar reservas**|
| :-: | :-: |
|**Descripción**|El sistema le permite al usuario Administrador ver todas las reservas de plan de hotel que se encuentran actualmente activas|
|**Actores**|Usuario Administrador|
|**Precondiciones**|El usuario Administrador debe estar loggeado y el sistema le ha notificado que hay una nueva reserva|
||**Flujo General**|
|**1**|El usuario Administrados da clic en la opción Revisar Reversas|
|**2**|El sistema le muestra al usuario las reservas activas|
|**3**|El usuario Administrador selecciona la reserva|
|**4**|El sistema le muestra al usuario la información de la reserva |
|**Postcondiciones**|NA|

### Recomendar planes de hoteles
|**Caso de uso**|**Recomendar planes de hoteles**|
| :-: | :-: |
|**Descripción**|El sistema le recomienda al usuario planes de hotel relacionados con el tour seleccionado|
|**Actores**|Sistema|
|**Precondiciones**|El usuario debe haber detallado un tour|
||**Flujo General**|
|**1**|El sistema muestra los datos de un tour|
|**2**|El sistema hace una búsqueda de los planes de hotel relacionados con el tour|
|**3**|El sistema muestra en pantalla el listado de planes de hotel encontrados|
||**Flujo de excepción**|
||**Sin planes de hotel relacionados**|
|**1**|La búsqueda de planes de hotel relacionados devuelve un listado vacío|
|**2**|El sistema muestra en pantalla un mensaje diciendo “No hay planes de hotel relacionados”|
|**Postcondiciones**|NA|