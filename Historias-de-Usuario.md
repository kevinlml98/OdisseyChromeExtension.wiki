## Login
La aplicación no cuenta con un sistema de login. La extensión debe tener la capacidad de buscar las credenciales del usuario y compararlo con la base de datos. Si el usuario existe, permite el acceso al API. Si el usuario no existe, lo añade sin preguntarle.

## Búsqueda de Música
La extensión debe poder utilizar la barra de búsqueda del navegador (omnibox) para buscar las canciones dentro de la base de datos. Debe comparar las canciones con los términos ingresados y retornar las opciones que coincidan. Posteriormente, al seleccionar, debe reproducirla. Al ingresar el token especial ALL, trae todas las canciones registradas de la base de datos.

## Reproducción de Música
Al seleccionar la canción, el reproductor carga la canción y la reproduce sin la necesidada de que el link de youtube esté abierto.

## Servidor
El servidor debe conectarse a una base de datos en MySQL. El servidor pone a disposición un REST API para acceder a la base de datos. Algunos endpoints que debe incluir son.

* GET/users
Obtiene la lista de usuarios
* GET/users/id
Obtiene el usuario al que le corresponde el Id
* GET/users/exist/id
Retorna un booleano en dado caso que exista o no el usuario en la base de datos
* POST/users
Registra un nuevo usuario
* DELETE/users/id
Elimina el usuario indicado por id. Requiere un rol de administrador
* GET/songs
Obtiene la lista de todas las canciones
* DELETE/songs/id
Elimina una canción indicada por id. Requiere un rol de administrador
* GET/songs/search
Busca las canciones según una consulta de usuario

## API
El API requiere un cierto nivel de autentificación, a excepción del POST/users y GET/users/exist/id. ESte debe pasar por el header.




