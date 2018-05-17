## Uso de Módulos del API

El uso del API es totalmente versátil para realizar peticiones de tipo POST o de tipo GET, para efectos prácticos y más trasparentes yo utilizare PostMan para mostrar el funcionamiento de los diferentes Módulos.

Los Modulos del API son Carpetas como tales, para los modulos de contribución se deben ubicar en la siguiente ruta \api\contrib

Los otros modulos son meramente del Core del API.

Usare el modulo de Clave para mostrarle el uso y la estructura del modulo.

- Debe existir una carpeta con el nombre del modulo ubicada en \api\contrib
- Dentro de clave debe existir un archivo llamado module.php
- La función \_bootMeUp debe ser completada con el nombre del modulo, como este modulo es ejemplo el \_bootMeUp se debe llamar ejemplo\_bootMeUp
- La función \_init() de igual manera debe llevar el nombre del modulo ejemplo\_init()
- El ejemplo\_init() es el que contiene un array de tareas.

En el siguiente codigo veremos que $paths es el Array con las funciones, cuando hacemos un GET enviamos un w este es el nombre del modulo o la carpeta, ahora vemos en $paths un r&#39; =&gt; &#39;hola&#39;, esto quiere decir que si yo quiero llegar a usar ese modulo debo enviar un w=clave y un r=ejemplo el &#39;action&#39; =&gt; &#39; module\_hola &#39;, quiere decir que ejecutara la función module\_hola, &#39;access&#39; =&gt; &#39;users\_openAccess&#39; quiere decir que el usuario no requiere estar logueado para ejecutar la función, este puede ser users\_openAccess o users\_loggedIn en el caso de requerir logueo,             &#39;file&#39; =&gt; &#39;ejemplo.php&#39; quiere decir que la función module\_hola se encuentra en el file ejemplo.php ubicado en la carpeta ejemplo y esa función será la que use los parámetros enviados y deberá retornar el resultado.

![](https://preview.ibb.co/bZ2NJy/1.png)

En el caso que queramos usar el método con parámetros les muestro el ejemplo de un\_usuario, este va a ejecutar la acción unUsuario ubicada en ejemplo.php, pero este caso vamos a pedir unos parámetros que son requeridos &quot;req&quot; =&gt; true

Vamos a pedir un nombre y apellido

Por lo tanto la consulta para llegar a ese modulo seria la siguiente:

http://api-demo.crlibre.org/api.php?w=ejemplo&amp;r=un\_usuario&amp;nombre=Walner&amp;apellido=Borbon