Para firmar un XML se debe de hacer uso del Token del certificado, el cual subimos en la sección de Upload del certificado o llave criptográfica

Los parámetros a enviar para poder firmar un XML son los siguientes:

w= signXML

r= signFE

p12Url= Este es el código que se obtiene al subir el certificado

inXml= Este debe ser el XML que se va a firmar, pero debe ir en base64

pinP12= Esta es la clave del certificado

tipodoc= Tipo de documento igual puede ser CCE CPCE RCE

b337c43a00ec8b0ed9882375d56b270f es el código que obtuvimos al subir el certificado

![](https://preview.ibb.co/nqVL5d/32.png)

El xml firmado viene en Base64, esto para que el parámetro se pase de una vez a envío a hacienda, la respuesta sería la siguiente:

![](https://preview.ibb.co/dsvWBJ/33.png)