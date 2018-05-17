### Upload del certificado o llave criptográfica

El certificado será el que utilicemos para firmar los XML, este método solicita que el usuario este logueado, para lo que es necesario enviar un sessionKey, usaremos el que obtuvimos en el módulo anterior.

Para subir el certificado debe enviar los siguientes valores:

w = fileUploader

r = subir\_certif

sessionKey=    Esta la obtenemos previamente

fileToUpload= Este es el archivo p12 es necesario que sea en . p12 con la p en minúscula

iam su nombre de usuario

![](https://preview.ibb.co/dvY7kd/6.png)


Esto nos va a retornar lo siguiente

![](https://preview.ibb.co/bts05d/7.png)

Esa información es idFile es el id del file en db, name es el nombre del archivo y downloadCode es el código que se utilizara para firmar los documentos.