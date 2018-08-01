### Creación de Usuario

La creación de usuarios se encuentra en el módulo llamado users este esta en `api/modules/users`

Para ver las funciones que tiene el módulo basta con abrir el archivo `module.php`

Para crear un usuario se debe enviar los siguientes parámetros:

* `w=users`
* `r=users_register`
* `fullName=` Nombre completo del Usuario
* `userName=` Esto es el nombre de usuario
* `email=` Esto es el correo del usuario
* `about=` Esta es una información extra del usuario
* `country=` Esta es información de Ubicación
* `pwd=` Esta es la contraseña para el usuario
* `type=` Este es el tipo de usuario

## Ejemplo

[http://api-demo.crlibre.org/api.php?w=users&amp;r=users\_register&amp;fullName=Walner%20Borbon&amp;userName=walner1borbon&amp;email=walner1borbon@gmail.com&amp;about=otro%20Usuaruio&amp;country=CR&amp;pwd=123&amp;type=1](http://api-demo.crlibre.org/api.php?w=users&amp;r=users_register&amp;fullName=Walner%20Borbon&amp;userName=walner1borbon&amp;email=walner1borbon@gmail.com&amp;about=otro%20Usuaruio&amp;country=CR&amp;pwd=123&amp;type=1)

![](https://preview.ibb.co/fBHdrJ/2.png)

Esto nos retorna una sessionKey, esa sesiónKey es la que nos identifica como un usuario logueado en el API, posteriormente veremos cómo se loguea un usuario en el API para asi obtener una nueva sessionKey