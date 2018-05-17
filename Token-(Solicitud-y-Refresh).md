### Solicitud de Token

Para solicitar el Token se debe de enviar 6 datos:

w = token

r = gettoken

grant\_type = password  para solicitar un token nuevo, mas adelante refresh\_token

client\_id = api-stag  api-stag en sambox y api-prod para produccion

username=    usuario de hacienda sambox o produccion

password   Password de hacienda sambox o producción

La parte de username y password se estará modificando en las siguientes versiones.

![](https://preview.ibb.co/fXBGdy/8.png)

Al enviar esto el Api responderá lo siguiente:

![](https://preview.ibb.co/iOijWJ/9.png)

La sección del Access\_Token es lo importante, ya que eso es lo que enviaremos a hacienda con el resto de infomacion para el envio de los comprobantes y consultas.

El token expira en 300s y el refresh token funciona durante 36000s por lo que si vamos a refrescar el token debe ser antes de ese tiempo.

### Solicitud de refrescar token

Para refrescar el token debemos de enviar menos paramentros.

w = token

r = refresh

grant\_type= refresh\_token        Esto dunciona solo 36000s después de solicitar el token

client\_id =api-stag  api-stag en sambox y api-prod para produccion

refresh\_token= el refresh\_token viene en la respuesta de solicitud del primer token

![](https://preview.ibb.co/fSnBBJ/10.png)

Por lo tanto la solicitud seria la siguiente

![](https://preview.ibb.co/cNNNJy/11.png)

Y el resultado sería el siguiente, con un nuevo token y un nuevo refresh\_token:

![](https://preview.ibb.co/jyH05d/12.png)