### Creación de Usuario

La creación de usuarios se encuentra en el módulo llamado users este esta en \api\modules\users

Para ver las funciones que tiene el modulo basta con abrir el archivo module.php

Para crear un usuario se debe enviar los siguientes parámetros:

w =  users

r=  users\_register

fullName =                        Esto es el nombre completo del Usuario

userName =  Esto es el nombre de usuario

email =   Esto es el correo del usuario

about =   Esta es una informacion extra del usuario

country=   Esta es informacion de Ubicación

pwd=   Esta es la contraseña para el usuario

El GET completo seria el siguiente:

[http://api-demo.crlibre.org/api.php?w=users&amp;r=users\_register&amp;fullName=Walner%20Borbon&amp;userName=walner1borbon&amp;email=walner1borbon@gmail.com&amp;about=otro%20Usuaruio&amp;country=CR&amp;pwd=123](http://api-demo.crlibre.org/api.php?w=users&amp;r=users_register&amp;fullName=Walner%20Borbon&amp;userName=walner1borbon&amp;email=walner1borbon@gmail.com&amp;about=otro%20Usuaruio&amp;country=CR&amp;pwd=123)

![](https://preview.ibb.co/fBHdrJ/2.png)

Esto nos retorna una sessionKey, esa sesiónKey es la que nos identifica como un usuario logueado en el API, posteriormente veremos cómo se loguea un usuario en el API para asi obtener una nueva sessionKey