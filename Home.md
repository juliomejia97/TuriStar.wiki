# :hotel: Bienvenidos a Tutistar Wiki!:hotel:

## Integrantes
 - <span style="color: blue">Julio Andrés Mejía Vera</span> \
:nerd_face: Estudiante de Ingeniería Industrial e Ingeniería de Sistemas \
:email: _correo institucional:_ julio.mejia@javeriana.edu.co

- <span style="color: blue">Juan Sebastián Osorio Garcia</span>\
:nerd_face: Estudiante de Ingeniería de Sistemas\
:email: _correo institucional:_ osorio\_j@javeriana.edu.co

- <span style="color: blue">Daniel Andrés Mendoza Pérez</span>\
:nerd_face: Estudiante de Ingeniería de Sistemas\
:email: _correo institucional:_ mendoza\_daniel@javeriana.edu.co

- <span style="color: blue">Daniel Fernando Beltrán Huertas</span>\
:nerd_face: Estudiante de Ingeniería de Sistemas\
:email: _correo institucional:_ beltran_daniel@javeriana.edu.co

## Tabla de contenidos

[**1. Casos de Uso** ](https://github.com/juliomejia97/TuriStar/wiki/Casos-de-Uso)\
[**2. End Points** ](https://github.com/juliomejia97/TuriStar/wiki/Endpoints)\
[**3. Bundle Context** ](https://github.com/juliomejia97/TuriStar/wiki/Bundle-Context)

## Introducción
El propósito del presente documento consiste en especificar la recolección de requerimientos de la aplicación web TuriStar, un sistema de turismo en el cual se pueden ver sitios turísticos y toures de diferentes ciudades y reservar planes de hotel y pasajes de viaje. Este documento parte de detallar los requerimientos identificados en el sistema y documenta los casos de uso correspondientes. Finalmente, se detallan los diagramas de bundle context y del modelo de dominio para la aplicación.

## Actores del sistema

|**Actor**|**Descripción**|**Privilegios**|
| - | - | - |
|**Visitante**|Usuario no autenticado en el sistema, puede consultar información acerca de sitios turísticos, toures, filtrar información por ciudades y registrarse en el sistema.|- Acceso a las páginas de consulta de información|
|**Usuario**|Usuario autenticado en el sistema, al igual que un visitante puede consultar información de sitios turísticos y de toures, adicionalmente, puede reservar planes de hotel y pasajes, recomendar y reservar toures, escribir reseñas y administrar su perfil de usuario.|<p>- Acceso a las páginas de consulta de información</p><p>- Acceso al portal de usuario</p><p>- Acceso a los servicios de reserva y de reseña</p><p></p>|
|**Administrador**|Usuario administrador del sistema, tiene privilegios para la creación, edición, actualización y eliminación de los datos relacionados con sitios turísticos, ciudades, hoteles y otros usuarios.|<p>- Acceso a las páginas de consulta de información.</p><p>- Acceso al portal de administrador</p>|