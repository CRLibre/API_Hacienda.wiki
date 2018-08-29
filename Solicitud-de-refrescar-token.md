Para refrescar el token debemos de enviar menos paramentros.

w = token

r = refresh

grant_type= refresh_token        Esto funciona solo 36000s después de solicitar el token

client_id =api-stag  api-stag en sambox y api-prod para produccion

refresh_token= el refresh_token viene en la respuesta de solicitud del primer token

![](https://preview.ibb.co/fSnBBJ/10.png)

Por lo tanto la solicitud seria la siguiente

![](https://preview.ibb.co/cNNNJy/11.png)

Y el resultado sería el siguiente, con un nuevo token y un nuevo refresh_token:

![](https://preview.ibb.co/jyH05d/12.png)