### Creación de clave para Mensaje Aceptación (Aceptación total, Parcialmente y Rechazo)

Para no hacer más larga la documentación, se explicará aquí el tema de Aceptación total, parcial o de rechazo.

La creación del XML del mensaje de Aceptación no implica que se cree una clave para él, lo que solicita es un número consecutivo, ya que el xml que se genera lleva una clave de 50 caracteres, pero es la clave del documento que se está aceptando.

Entonces para crear el xml de mensaje de aceptación (total, parcial o rechazo) lo único que se requiere es la sección de consecutivo de la respuesta del API.

Para solicitarlo se envían los siguientes datos:

Para enviar a creación de la clave de Nota de Debito se envían los siguientes parámetros (En mi caso Cedula Física)

 w=clave

 r=clave

 tipoCedula =  fisico o juridico    fisico

 cedula =  Numero de Cedula  702320717

 codigoPais =  código del país    506

 consecutivo =  codigo de 10 numeros   1522773402

 situacion =  normal contingencia sin internet  normal

 codigoSeguridad =  codigo de 8 numeros  07756342

 tipoDocumento =  FE ND NC TE CCE CPCE RCE  Este puede ser CCE CPCE RCE

CCE | Confirmación Comprobante Electrónico

https://api-demo.crlibre.org/api.php?w=clave&r=clave&tipoCedula=fisico&cedula=702320717&situacion=normal&codigoPais=506&consecutivo=000000001&codigoSeguridad=07756342&tipoDocumento=CCE


![](https://preview.ibb.co/m78Uyy/19.png)

CPCE | Confirmación Parcial Comprobante Electrónico

https://api-demo.crlibre.org/api.php?w=clave&r=clave&tipoCedula=fisico&cedula=702320717&situacion=normal&codigoPais=506&consecutivo=000000001&codigoSeguridad=07756342&tipoDocumento=CPCE

![](https://preview.ibb.co/dAHNJy/20.png)

RCE | Rechazo Comprobante Electrónico

https://api-demo.crlibre.org/api.php?w=clave&r=clave&tipoCedula=fisico&cedula=702320717&situacion=normal&codigoPais=506&consecutivo=000000001&codigoSeguridad=07756342&tipoDocumento=RCE

![](https://preview.ibb.co/i6tUyy/21.png)