### Creación de Clave para los XML de Factura Electrónica

Entre los parámetros a enviar se pueden enviar según el tipo de clave requerido, en este caso será para Factura electrónica (FE) pero voy a detallar los parámetros para las futuras contrucciones de claves.

++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

tipoDocumento tiene las siguientes opciones:

FE  Factura Electronica

ND  Nota de Debito

NC  Nota de Credito

TE  Tiquete Electronico

CCE  Confirmacion Comprabante Electronico

CPCE  Confirmacion Parcial Comprbante Electronico

RCE  Rechazo Comprobante Electronico

++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

 tipoCedula = fisico o juridico

++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

situacion = normal   En el caso de que la situación se normal

contingencia  En el caso de que se tenga que enviar una clave de contingencia

sininternet En el caso de que se tenga que hacer sin internet

++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

Para enviar a creación de la clave se envían los siguientes paramentros (En  mi caso Cedula Fisica)

 w=clave

 r=clave

 tipoCedula=   fisico o juridico

 cedula=  Numero de Cedula    702320717

 codigoPais=  código del país    506

 consecutivo=  codigo de 10 numeros   1522773402 (Numero de Factura)

 situacion=  nomal contingencia sininternet  normal

 codigoSeguridad=  codigo de 8 numeros  07756342 (Numero aleatorio)

 tipoDocumento=  FE ND NC TE CCE CPCE RCE  FE

 terminal= código de 5 números 00001 (número de terminal)

 sucursal= código de 3 números 001 (número de sucursal)

https://api-demo.crlibre.org/api.php?w=clave&r=clave&tipoCedula=fisico&cedula=702320717&situacion=normal&codigoPais=506&consecutivo=1522773402&codigoSeguridad=07756342&tipoDocumento=FE&terminal=00001&sucursal=001

![](https://preview.ibb.co/m2WhJy/13.png)

El API devolverá 2 valores, uno es la clave solicitada y el otro es un consecutivo, el consecutivo y la clave debe de ser insertados en el XML, por esa razón el API le devuelve los 2 de una vez.

![](https://preview.ibb.co/iqOwdy/14.png)