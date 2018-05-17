### Loging en el API

Dado que el api utiliza 2 tipos de validación de usuarios ( users\_openAccess o users\_loggedIn ), en el caso de los modulos users\_openAccess no se requiere un sessionKey para ejecutarlos, pero en los que son users\_loggedIn si se requiere enviar al API una autentificación, por lo que en este paso le explicare la manera de obtener una.

Para ello se debe de interactuar con el modulo users pero el método que vamos a invocar será el users\_log\_me\_in

Para solicitar una nueva sessionKey se deben enviar los siguientes valores:

w = users

r = users\_log\_me\_in

userName =    userName previamente registrado

pwd=    un password registrado

Parametros enviados:

![](https://preview.ibb.co/haOwdy/3.png)


Al ejecutar esta petición el API nos devolverá lo siguiente:

![](https://preview.ibb.co/c7spyy/4.png)


Ese sessionKey es el que se debe de enviar a los métodos que son de tipo users\_loggedIn

### LogOut del API

El api tiene la función de users\_log\_me\_out para cerrar la sesión, los parámetros a enviar son:

w:users

r:users\_log\_me\_out

sessionKey:be609c8185bb60fb013384bab3a12368

iam:walner1borbon

![](https://preview.ibb.co/jg9DQd/5.png)