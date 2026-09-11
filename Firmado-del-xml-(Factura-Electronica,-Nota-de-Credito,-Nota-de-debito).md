### Firmado del XML (Factura Electrónica, Nota de Crédito, Nota de Débito)

> **Nota v4.4:** El módulo `firmarXML` solo soporta comprobantes con esquema v4.4. Los XML generados con versiones anteriores ya no pueden firmarse con este módulo. Asegúrese de generar el XML con las rutas `gen_xml_fe`, `gen_xml_nc` o `gen_xml_nd` actualizadas (ver [[Actualización a v4.4]]).

Para firmar un XML se debe de hacer uso del certificado, el cual subimos en la sección de [[Upload del certificado o llave criptográfica]]

Los parámetros a enviar para poder firmar un XML son los siguientes:

`w`: `firmarXML`

`r`: `firmar`

`p12Url`: Este es el código que se obtiene al subir el certificado

`inXml`: Este debe ser el XML que se va a firmar, pero debe ir en base64

`pinP12`: Esta es la clave del certificado

b337c43a00ec8b0ed9882375d56b270f es el código que obtuvimos al subir el certificado.

El XML firmado viene en Base64, esto para que el parámetro se pase de una vez a envío a hacienda, la respuesta sería la siguiente:

![](https://i.ibb.co/BNZ84vr/Screenshot-2025-01-22-at-5-16-36-PM.jpg)

### Envío a Hacienda del XML de Factura Electrónica, Nota de Crédito, Nota de Débito

Para realizar un envío de XML debo enviar al API los siguientes campos:

`w`: `send`

`r`: `json`

`token`: El token debe solicitarse antes, no puede estar vencido

`clave`: Esta es la clave del XML que vamos a enviar

`fecha`: La fecha debe ser la del XML

`emi_tipoIdentificacion`: Esto es el tipo de cédula del emisor (01 físico o 02 jurídico)

`emi_numeroIdentificacion`: Este el número de cédula del emisor

`recp_tipoIdentificacion`: Esto es el tipo de cédula del emisor (01 físico o 02 jurídico)

`recp_numeroIdentificacion`: Este el número de cédula del emisor

`comprobanteXml`: Este es el XML firmado y en base64

![](https://preview.ibb.co/h0cdrJ/34.png)

La respuesta de Hacienda debe ser un 202, esto quiere decir que se recibió el XML, pero no explícitamente que fue aceptado, para verificar si fue aceptado debe realizar otra consulta.

![](https://preview.ibb.co/jBYJrJ/35.png)

En caso de no ser así, Hacienda responde un 403. La descripción del error lo pueden encontrar en text, ahí se describe la razón del error, que normalmente es por un token ya vencido o por que la clave ya fue recibida. En este ejemplo dice al final "error: Key not authorized", eso es porque mi token ya se venció.

![](https://preview.ibb.co/cGfbdy/36.png)