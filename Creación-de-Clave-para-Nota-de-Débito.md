### Creación de Clave para Nota de Débito

Para enviar a creación de la clave de Nota de Debito se envían los siguientes parámetros (En  mi caso Cedula Física)

 w=clave

 r=clave

 tipoCedula=   fisico o juridico    fisico
 cedula=  Numero de Cedula    702320717

 codigoPais=  código del país    506

 consecutivo=  codigo de 10 numeros   1522773402

 situacion=  nomal contingencia sininternet  normal

 codigoSeguridad=  codigo de 8 numeros  07756342

 tipoDocumento=  FE ND NC TE CCE CPCE RCE  ND

https://api-demo.crlibre.org/api.php?w=clave&r=clave&tipoCedula=fisico&cedula=702320717&situacion=normal&codigoPais=506&consecutivo=1522773402&codigoSeguridad=07756342&tipoDocumento=ND

![](https://preview.ibb.co/ed42Jy/17.png)


El API devolverá 2 valores, uno es la clave solicitada y el otro es un consecutivo, el consecutivo y la clave debe de ser insertados en el XML, por esa razón el API le devuelve los 2 de una vez.

![](https://preview.ibb.co/g5SdrJ/18.png)