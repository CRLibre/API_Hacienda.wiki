## Login en el API

Dado que el API utiliza 2 tipos de validación de usuarios ( `users_openAccess` o `users_loggedIn` ), en el caso de los módulos `users_openAccess` no se requiere un _sessionKey_ para ejecutarlos, pero en los que tienen `users_loggedIn` sí se requiere enviar al API una autenticación, por lo que en este paso se explicará la manera de obtener una.

Para ello se debe de interactuar con el módulo users pero el método que vamos a invocar será el `users_log_me_in`

Para solicitar una nueva _sessionKey_ se deben enviar los siguientes valores:

* `w=users`
* `r=users_log_me_in`
* `userName=` usuario [previamente registrado](https://github.com/CRLibre/API_Hacienda/wiki/Creaci%C3%B3n-de-Usuario)
* `pwd=` contraseña [registrada](https://github.com/CRLibre/API_Hacienda/wiki/Creaci%C3%B3n-de-Usuario)

Parametros enviados:

![](https://preview.ibb.co/haOwdy/3.png)


Al ejecutar esta petición el API nos devolverá lo siguiente:

![](https://preview.ibb.co/c7spyy/4.png)


Ese sessionKey es el que se debe de enviar a los métodos que son de tipo users\_loggedIn

### LogOut del API

El api tiene la función de `users_log_me_out` para cerrar la sesión, los parámetros a enviar son:

```
w:users
r:users_log_me_out
sessionKey:be609c8185bb60fb013384bab3a12368
iam:walner1borbon
```

![](https://preview.ibb.co/jg9DQd/5.png)