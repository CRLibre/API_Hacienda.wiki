### Creación de clave para Mensaje Aceptación (Aceptación total, Parcialmente y Rechazo)

Para no hacer más larga la documentación, explicare aquí el tema de Aceptación total, parcial o de rechazo.

La creación del XML del mensaje de Aceptación no implica que se cree una clave para el, lo que solicita es un numero consecutivo, ya que el xml que se genera lleva una clave de 50 caracteres, pero es la clave del documento que se está aceptando.

Entonces para crear el xml de mensaje de aceptación (total, parcial o rechazo) lo único que se requiere es la sección de consecutivo de la respuesta del API.

Para solicitarlo se envían los siguientes datos:

Para enviar a creación de la clave de Nota de Debito se envían los siguientes parámetros (En mi caso Cedula Física)

 w=clave

 r=getClave

 tipoCedula=   fisico o juridico    fisico
 cedula=  Numero de Cedula    702320717

 codigoPais=  código del país    506

 consecutivo=  codigo de 10 numeros   1522773402

 situacion=  nomal contingencia sininternet  normal

 codigoSeguridad=  codigo de 8 numeros  07756342

 tipoDocumento=  FE ND NC TE CCE CPCE RCE  Este puede ser CCE CPCE RCE

CCE | Confirmación Comprobante Electrónico

![](https://preview.ibb.co/m78Uyy/19.png)

CPCE | Confirmación Parcial Comprobante Electrónico

![](https://preview.ibb.co/dAHNJy/20.png)

RCE | Rechazo Comprobante Electrónico

![](https://preview.ibb.co/i6tUyy/21.png)