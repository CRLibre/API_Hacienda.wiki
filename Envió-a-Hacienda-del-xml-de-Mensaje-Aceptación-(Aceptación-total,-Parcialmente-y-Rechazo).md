# ## ### 
***
### Envío a Hacienda del xml de Mensaje Aceptación (Aceptación total, Parcialmente y Rechazo)

### Comprobación de documentos

Para la comprobación de documentos se usa el modulo de consultar y se usa el método de consultarCom.

Funciona para consultar cualquiera de los tipos de documentos.

Los parámetros a enviar son los siguientes:

w:consultar

r:consultarCom

clave:   La clave del documento a consultar

token:  un token válido para hacer la consulta

![](https://preview.ibb.co/fEu2Jy/37.png)

La respuesta nos va a devolver un ind-estado donde se refleja el estado del comprobante y además un respuesta-xml el cual viene en base64 y es obligatorio enviarlo al receptor jundo con el comprobante pdf y la factura XML. Por lo tanto, cuando se le envía al cliente la factura se deben enviar en total los 3 archivos.


![](https://preview.ibb.co/fFkyrJ/38.png)