### Creación de XML para notas de débito
 Importante: Para entender cada uno de los elementos de este documento

**Se recomienda leer la documentación respectiva del ministerio de hacienda CR.**

**Ejemplo de una solicitud para notas de débito**

w:genXML

r:gen_xml_nd

clave:[Creación de Clave para los XML de Factura Electrónica](https://github.com/CRLibre/API_Hacienda/wiki/Creaci%C3%B3n-de-Clave-para-los-XML-de-Factura-Electr%C3%B3nica)

consecutivo: (tambien es el link de creación de clave) [Creación de Clave para los XML de Factura Electrónica](https://github.com/CRLibre/API_Hacienda/wiki/Creaci%C3%B3n-de-Clave-para-los-XML-de-Factura-Electr%C3%B3nica)

fecha_emision: formato(yyyy-mm-ddT12:00:00-00:00)

emisor_nombre: pepe

emisor_tipo_indetif: 01 

emisor_num_identif: 707770777

nombre_comercial: pepe inc.

emisor_provincia:6

emisor_canton:02

emisor_distrito:03

emisor_barrio:01

emisor_otras_senas: Frente a la escuela

emisor_cod_pais_tel:506

emisor_tel:77777777

emisor_cod_pais_fax:506

emisor_fax:00000000

emisor_email:pepe@pepeinc.com

receptor_nombre:pablo

receptor_tipo_identif:01

receptor_num_identif:909990997

receptor_provincia:6

receptor_canton:02

receptor_distrito:03

receptor_barrio:01

receptor_cod_pais_tel:506

receptor_tel:84922891

receptor_cod_pais_fax:506

receptor_fax:00000000

receptor_email:pablo@hotmail.com

condicion_venta:01

plazo_credito:0

medio_pago:01

cod_moneda:CRC

tipo_cambio:564.48

total_serv_gravados:0

total_serv_exentos:200000

total_merc_gravada:0

total_merc_exenta:0

total_gravados:0

total_exentos:200000

total_ventas:200000

total_descuentos:0

total_ventas_neta:200000

total_impuestos:0

total_comprobante:200000

otros:Muchas gracias

++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
```javascript
detalles:`{
      "1":[
      "1",
      "Sp",
      "Honorarios",
      "100000",
      "100000",
      "100000",
      "100000",
      "1000",
      "Pronto pago",
      {/*nodo de impuestos*/
         "0":[
            "01",/*Código*/
            "13",/*tarifa*/
            "1300"/*monto*/
         ],
         "1":[
            "01",
            "13",
            "1300"
         ]
      }
   ],
   "2":[
      "1",
      "Sp",
      "Honorarios",
      "100000",
      "100000",
      "100000",
      "100000"
   ]
}`
```

++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

infoRefeTipoDoc:01

infoRefeNumero:00015051800070232071700100001011522773426107756366

infoRefeFechaEmision:2018-05-15T16:00:00-06:00

infoRefeCodigo:03

infoRefeRazon:Falta de informacion


## Respuesta correcta

``{
    "resp": {
        "clave": "00019051800070232071700100001011522773437107756377",
        "xml": "PD94bWwgdmVyc2lvbiA9ICIxLjAiIGVuY29kaW5nID0gInV0Zi04IgogICAgICAgID8+CjxOb3RhQ ...``
