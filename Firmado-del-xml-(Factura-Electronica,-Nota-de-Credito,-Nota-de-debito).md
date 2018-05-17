### Firmado del xml Factura Electrónica

Para firmar un XML se debe de hacer uso del Token del certificado, el cual subimos en la sección de Upload del certificado o llave criptográfica

Los parámetros a enviar para poder firmar un XML son los siguientes:

w= signXML

r= signFE

p12Url=                                 Este es el código que se obtiene al subir el certificado

inXml=                                 Este debe ser el XML que se va a firmar, pero debe ir en base64

pinP12=                                Esta es la clave del certificado

tipodoc=                         Tipo de documento igual puede ser FE

b337c43a00ec8b0ed9882375d56b270f es el código que obtuvimos al subir el certificado.

![](https://preview.ibb.co/j4X05d/26.png)

El xml firmado viene en Base64, esto para que el parámetro se pase de una vez a envio a hacienda, la respuesta seria la siguiente:

![](https://preview.ibb.co/gFY7kd/27.png)

### Firmado del xml Nota de Crédito

Para firmar un XML se debe de hacer uso del Token del certificado, el cual subimos en la sección de Upload del certificado o llave criptográfica

Los parámetros a enviar para poder firmar un XML son los siguientes:

w= signXML

r= signFE

p12Url=                                 Este es el código que se obtiene al subir el certificado

inXml=                                 Este debe ser el XML que se va a firmar, pero debe ir en base64

pinP12=                                Esta es la clave del certificado

tipodoc=                         Tipo de documento igual puede ser NC

b337c43a00ec8b0ed9882375d56b270f es el código que obtuvimos al subir el certificado.

![](https://preview.ibb.co/fjoUyy/28.png)

El xml firmado viene en Base64, esto para que el parámetro se pase de una vez a envio a hacienda, la respuesta seria la siguiente:

![](https://preview.ibb.co/g2jPWJ/29.png)

### Firmado del xml Nota de Debito

Para firmar un XML se debe de hacer uso del Token del certificado, el cual subimos en la sección de Upload del certificado o llave criptográfica

Los parámetros a enviar para poder firmar un XML son los siguientes:

w= signXML

r= signFE

p12Url=                                 Este es el código que se obtiene al subir el certificado

inXml=                                 Este debe ser el XML que se va a firmar, pero debe ir en base64

pinP12=                                Esta es la clave del certificado

tipodoc=                         Tipo de documento igual puede ser ND

b337c43a00ec8b0ed9882375d56b270f es el código que obtuvimos al subir el certificado.

![](https://preview.ibb.co/b2a9yy/30.png)

El xml firmado viene en Base64, esto para que el parámetro se pase de una vez a envio a hacienda, la respuesta seria la siguiente:

![](https://preview.ibb.co/bvQnkd/31.png)

### Firmado del xml Mensaje de Aceptación (Pendiente solucionar error)

Para firmar un XML se debe de hacer uso del Token del certificado, el cual subimos en la sección de Upload del certificado o llave criptográfica

Los parámetros a enviar para poder firmar un XML son los siguientes:

w= signXML

r= signFE

p12Url=                                 Este es el código que se obtiene al subir el certificado

inXml=                                 Este debe ser el XML que se va a firmar, pero debe ir en base64

pinP12=                                Esta es la clave del certificado

tipodoc=                         Tipo de documento igual puede ser CCE CPCE RCE

b337c43a00ec8b0ed9882375d56b270f es el código que obtuvimos al subir el certificado

![](https://preview.ibb.co/nqVL5d/32.png)

El xml firmado viene en Base64, esto para que el parámetro se pase de una vez a envio a hacienda, la respuesta seria la siguiente:


![](https://preview.ibb.co/dsvWBJ/33.png)

### Envió a Hacienda del xml de Factura Electrónica, Notas de Credito, Notas de Debito

Para realizar un envio de xml debo enviar al API los siguientes campos:

w:send

r:json

token:  el token debe solicitarse antes,  no puede ser vencido

clave:  Esta es la clave del xml que vamos a enviar

 fecha:  La fecha debe ser la del XML

emi\_tipoIdentificacion:   Esto es el tipo de cedula del emisor 01 fisico o 02 juridico

emi\_numeroIdentificacion: Este el numero de cedula del emisor

recp\_tipoIdentificacion:  Esto es el tipo de cedula del emisor 01 fisico o 02 juridico

recp\_numeroIdentificacion:  Este el numero de cedula del emisor

comprobanteXml:  Este es el xml firmado y en base64

![](https://preview.ibb.co/h0cdrJ/34.png)

La respuesta de Hacienda debe ser un 202, esto quiere decir que se recibió el xml, pero no explícitamente que fue aceptado, para verificar si fue aceptado debe realizar otra consulta.

![](https://preview.ibb.co/jBYJrJ/35.png)

En caso de no ser asi hacienda responde un 403, la descripción del error lo pueden encontrar en text, ahí se describe la razón del error, normalmente es por un token ya vencido o por que la clave ya fue recibida, en este ejemplo dice al final error: Key not authorized eso es porque mi token ya se vencio.

![](https://preview.ibb.co/cGfbdy/36.png)