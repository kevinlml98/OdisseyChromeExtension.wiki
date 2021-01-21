Para los amantes de escuchar música mientras navegan en la web, Odyssey Music Extension es una extensión de navegador web para sistemas Chromium. Sus funcionalidades principales serían las de buscar música y reproducirla, además de un sistema de recomendaciones.

## Cliente

### Login
La aplicación no va a contar propiamente con un login, sino que debido a que va a ser para Google Chrome o algún explorador basado en Chromium, debe buscar los credenciales del usuario que está logueado, para así tener referencia a los datos. Si el usuario existe en la base de datos usa ese usuario, en caso de no existir, lo registra sin preguntarle al usuario.
 
### Búsqueda de Música
Se va a usar el omnibox para buscar las canciones. Debe verificar con la metadata que se encuentra en la base de datos, para obtener las posibles opciones que coincidan con la canción insertada. Posteriormente al seleccionar una canción, la extensión va a proceder a reproducirla.

Las extensiones de Chromium se pueden habilitar según eventos. Uno de estos eventos es escribir un keyword específico en el Omnibox (barra principal de búsqueda). Para el caso de la tarea, la extensión se habilita con el keyword @odyssey. La búsqueda en el omnibox puede no ser exacta. El usuario puede buscar por nombre de artista, por nombre de canción o por partes de la letra. También soporta el token especial ALL que trae todas las canciones registradas en la base de datos.

### Reproducción Musical
Al encontrar la canción deseada va a cargar un html de YouTube el cual contiene una referencia al video. La idea es que se reproduzca la canción sin que el usuario tenga que tener un link de YouTube abierto. Para obtener el html del video, se usa el botón de compartir y sale la opción de obtener el html, como se muestra en la figura 1. La aplicación va a tener una interfaz pequeña que funcione como mini reproductor. En la Figura 2. Se puede apreciar un ejemplo de cómo sería esa interfaz.

## Server

El componente esencial del servidor es la base de datos en MySQL. Es responsabilidad del equipo, investigar cómo utilizar MySQL y diseñar correctamente las tablas para almacenar todos los datos requeridos por la extensión

El servidor expone su funcionalidad a través de un REST API que puede ser implementado en cualquier framework y lenguaje que desee (se sugiere utilizar ASP Core y C#).
Todos los API requieren cierto nivel de autenticación a excepción de POST /users y GET /users/exists?id=. Todos los API a excepción de los indicados, requieren que se pase por header el nombre del usuario y si no existe, se rechaza la petición. 
