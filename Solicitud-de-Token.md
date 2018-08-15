# Solicitud de Token

Para solicitar el Token se debe de enviar 6 datos:

w = token

r = gettoken

grant_type = password  para solicitar un token nuevo, mas adelante refresh_token

client_id = api-stag  api-stag en sambox y api-prod para producción

username=    usuario de hacienda sambox o produccion

password   Password de hacienda sambox o producción

La parte de username y password se estará modificando en las siguientes versiones.

![](https://preview.ibb.co/fXBGdy/8.png)

Al enviar esto el Api responderá lo siguiente:

![](https://camo.githubusercontent.com/cd30ffee1896e70ca7e824ea4a9111b5d5920fef/68747470733a2f2f707265766965772e6962622e636f2f6658424764792f382e706e67)

![](https://preview.ibb.co/iOijWJ/9.png)

La sección del Access_Token es lo importante, ya que eso es lo que enviaremos a hacienda con el resto de información para el envío de los comprobantes y consultas.

El token expira en 300s y el refresh token funciona durante 36000s por lo que si vamos a refrescar el token debe ser antes de ese tiempo.
