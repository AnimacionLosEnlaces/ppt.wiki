# Ejemplos y recomendaciones en PHP

## Crear bucles con contenido HTML

Para crear un bucle, por ejemplo de n repeticiones usando la sentencia "for", podemos cambiar las llaves que contienen el bucle con dos puntos ":" y finalizarlo con la sentencia "endfor", de esta forma podemos cerrar el código PHP y escribir directamente en HTML

Así abrimos un bucle de 10 repeticiones:

`<?php for($n=0;$n<10;$n++) : ?>`

A continuación vendrá el código HTML que se repetirá, en el que podemos poner la variable n en cualquier momento

`<?php echo $n ?>`

Y terminamos el bucle con:

`<?php endfor ?>`