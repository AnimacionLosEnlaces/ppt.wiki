## Librerías
Para que los miembros del equipo puedan trabajar de forma coordinada, cada parte del código deberá aplicarse en su archivo correspondiente: prototipo en .html .css, interactividad cliente en .js, y programación servidor en .php

Para ello deberán crearse las correspondientes librerías.

IMPORTANTE: Recuerda que en una librería .js no puede ejecutarse código PHP, por lo que algunas variables (como las pasadas por formulario) deberán declararse en la página php antes de cargar el archivo externo con los scripts.

Ejemplo:

`<script>`

  `var duracion = <?php echo (isset($_GET['duracion'])) ? $_GET['duracion'] : 0 ?>;`

`</script>`

`<script src="js/game.js"></script>`


## Modo offline
Se recomienda que el juego pueda funcionar en modo oflline, lo que significa que las librerías y fuentes deben alojarse de modo local.

