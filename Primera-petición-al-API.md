## Primera petición al API

Las Peticiones al Api se realizan en Base al url o IP donde se encuentra el sitio, para mis efectos yo utilizare el API que se encuentra en demo de CRLibre.

La URL es [http://api-demo.crlibre.org/api.php](http://api-demo.crlibre.org/api.php)

Para el uso del Api tenemos que enviar un key=Value

Para nuestro primer test se va a llamar a una función de ejemplo en el modulo ejemplo

Este Modulo se llama ejemplo, dentro de module.php existe un array con rutas, esas rutas hacen referencia a funciones ubicadas ya sea en el mismo archivo php o en un file aparte de extencion .php, esto lo veremos a profundidad más adelante, ahorita nos enfocaremos en el método hola

![](https://image.ibb.co/dRe2Jy/1.png)

Para realizer este test vamos a enviarle al api 2 parametros, un W que es el nombre del modulo (Mejor dicho el nombre de la carpeta) y un R que es el método que ejecutara dentro del module.php

Por un GET el api vamos a realizar la consulta, esta URL se puede abrir en cualquier navegador.

http://api-demo.crlibre.org/api.php?w=ejemplo&amp;r=hola

Esto nos va a retornar un saludo desde el modulo hola :)

![](https://image.ibb.co/iRoJrJ/2.png)