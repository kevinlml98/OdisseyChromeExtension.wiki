## Login
La aplicación no cuenta con un sistema de login. La extensión debe tener la capacidad de buscar las credenciales del usuario y compararlo con la base de datos. Si el usuario existe, permite el acceso al API. Si el usuario no existe, lo añade sin preguntarle.

## Búsqueda de Música
La extensión debe poder utilizar la barra de búsqueda del navegador (omnibox) para buscar las canciones dentro de la base de datos. Debe comparar las canciones con los términos ingresados y retornar las opciones que coincidan. Posteriormente, al seleccionar, debe reproducirla. Al ingresar el token especial ALL, trae todas las canciones registradas de la base de datos.

## Reproducción de Música
Al seleccionar la canción, el reproductor carga la canción y la reproduce sin la necesidada de que el link de youtube esté abierto.

## Servidor
El servidor debe conectarse a una base de datos en MySQL. El servidor pone a disposición un REST API para acceder a la base de datos. Algunos endpoints que debe incluir son.

