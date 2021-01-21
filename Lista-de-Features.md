# Servidor
El servidor está compuesto por dos partes:
* El REST API en NodeJs utilizando las librerías de express ,  body-parse y mysql.
* La base de datos, desarrollada con el gestor MySQL

## API
* Añadir usuario
* Retornar usuario
* Retornar todos los usuarios
* Verificar existencia de usuario mediante correo electrónico
* Verificar existencia de usuario mediante ID
* Eliminar usuario mediante ID
* Búsqueda de canciones por palabra clave
* Retornar canción mendiante ID
* Retornar lista de canciones mediante el token ALL
* Eliminar canción
* Autentificación: por medio del header en la consultas del usuario. Si el usuario no se encuentra registrado en la base de datos, no puede acceder a los servicios del API.
* Permisos especiales: para poder eliminar registros, el API requiere que el usuario poseea permisos de administrador. Este permiso se identifica en el registro de la base de datos del usuario.
* Seguridad: el API posee una capa de seguridad, el cual utiliza unicamente los SP disponibles en la base de datos para poder trabajar con la misma. Esto evita inyección de SQL

## Base de Datos
* Subprocesos Programados: Los SP permiten actualizar la base de datos y realizar ciertas operaciones de forma fácil y segura. Facilita el desarrollo del API.
* Tabla de canciones: podemos encontrar todas las canciones regitradas, con el nombre del artísta, el ID de la canción, el nombre del álbum y la imagen correspondiente a la carátula de la misma.
* Tabla de palabras claves: de esta forma se pueden identificar las canciones por medio de palabras claves.
* Tabla de usuario: en esta tabla encontramos la dirección de correo electrónico del usuario y los permisos que este posee

# Cliente
El cliente se encarga de realizar las peticiones al API, ejecutar las acciones de reproducción de música y trabajar con los elementos del ChromeExtesion 

* Añadir usuario: Busca en el storage del navegador el correo electrónico del usuario y realiza la petición al API. Si el usuario existe, entonces habilita el resto de funciones, si no entonces lo registra si preguntar al usuario.
* Pupop: cuenta con un cuadro HTML plegable, en el cual podemos acceder a los comandos del reproductor con la facilidad de una interfaz de usuario.
* Reproducir canción
* Detener canción
* Adelantar o atrasar canción mediante barra de progreso
* Subir o bajar el volumen mediante la barra de volumen
* Canción siguiente
* Canción anterior
* Nombre del artista
* Nombre del álbum
* Imagen de portada del álbum
* Titulo de la canción
* Omnibox: utiliza la barra de búsqueda del navegador, con la palabra clave @odyssey. Despliega una lista de canciones que coincidan con la palabra ingresada. También, pone a disposición todas las canciones disponibles en la base de datos, con el token especial ALL