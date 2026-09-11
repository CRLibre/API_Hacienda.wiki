### Creación de xml Nota de Débito (v4.4)

Genera un XML de Nota de Débito conforme al esquema v4.4 de Hacienda.

**Módulo:** `w=genXML` · **Ruta:** `r=gen_xml_nd`

La respuesta incluye `clave` y `xml` (XML sin firmar, codificado en base64).

Para conocer los cambios respecto a versiones anteriores, consulte [[Actualización a v4.4]].

#### Diferencias respecto a Factura Electrónica

* El receptor es **opcional**. Para omitirlo, envíe `omitir_receptor=true`.
* `informacion_referencia` es **requerido** (reemplaza los antiguos parámetros `infoRefeTipoDoc`, `infoRefeNumero`, etc.).

Los parámetros y estructuras JSON son equivalentes a [[Creación de xml Nota de Crédito]].

#### Parámetros requeridos

| Parámetro | Descripción |
|-----------|-------------|
| `clave` | Clave de 50 dígitos (ver [[Creación de Clave para Nota de Débito]]) |
| `proveedor_sistemas` | Identificación del proveedor de sistemas |
| `codigo_actividad_emisor` | Código de actividad económica del emisor (6 dígitos) |
| `consecutivo` | Número consecutivo de 20 dígitos |
| `fecha_emision` | Formato `YYYY-MM-DDThh:mm:ss` |
| `emisor_nombre`, `emisor_tipo_identif`, `emisor_num_identif` | Datos del emisor |
| `emisor_provincia`, `emisor_canton`, `emisor_distrito`, `emisor_otras_senas`, `emisor_email` | Ubicación y contacto del emisor |
| `condicion_venta` | Código de condición de venta |
| `medios_pago` | Arreglo JSON de medios de pago |
| `cod_moneda`, `tipo_cambio` | Moneda y tipo de cambio |
| `total_ventas`, `total_ventas_neta`, `total_comprobante` | Totales |
| `detalles` | Arreglo JSON de líneas de detalle |
| `informacion_referencia` | Arreglo JSON con referencia al documento original |

#### Estructura de `informacion_referencia`

```json
[
  {
    "tipoDoc": "01",
    "numero": "50620032400020536006000100001010000000017100000017",
    "fechaEmision": "2023-10-01T12:00:00",
    "codigo": "03",
    "razon": "Cargo adicional por servicio"
  }
]
```

#### Estructura mínima de `detalles`

```json
[
  {
    "codigoCABYS": "0111100000100",
    "cantidad": 1,
    "unidadMedida": "Sp",
    "detalle": "Honorarios",
    "precioUnitario": 100000.00,
    "montoTotal": 100000.00,
    "subTotal": 100000.00,
    "impuestoAsumidoEmisorFabrica": 0.00,
    "impuestoNeto": 13000.00,
    "montoTotalLinea": 113000.00,
    "impuesto": [
      {"codigo": "01", "codigoTarifa": "08", "tarifa": 13.00, "monto": 13000.00}
    ]
  }
]
```

#### Ejemplo POST

```bash
curl --request POST \
  --url https://api-demo.crlibre.org/api.php \
  --header "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "w=genXML" \
  --data-urlencode "r=gen_xml_nd" \
  --data-urlencode "clave=50620032400310123456700100001010000000017100000017" \
  --data-urlencode "proveedor_sistemas=ProveedorXYZ" \
  --data-urlencode "codigo_actividad_emisor=401002" \
  --data-urlencode "consecutivo=00100001010000000017" \
  --data-urlencode "fecha_emision=2024-02-07T12:00:00" \
  --data-urlencode "emisor_nombre=Empresa XYZ" \
  --data-urlencode "emisor_tipo_identif=01" \
  --data-urlencode "emisor_num_identif=3101234567" \
  --data-urlencode "emisor_provincia=3" \
  --data-urlencode "emisor_canton=01" \
  --data-urlencode "emisor_distrito=01" \
  --data-urlencode "emisor_otras_senas=Direccion de prueba" \
  --data-urlencode "emisor_email=empresa@example.com" \
  --data-urlencode "receptor_nombre=Cliente ABC" \
  --data-urlencode "receptor_tipo_identif=02" \
  --data-urlencode "receptor_num_identif=206540123" \
  --data-urlencode "condicion_venta=01" \
  --data-urlencode 'medios_pago=[{"tipoMedioPago":"01","totalMedioPago":113000.00}]' \
  --data-urlencode "cod_moneda=CRC" \
  --data-urlencode "tipo_cambio=1.00" \
  --data-urlencode "total_ventas=100000.00" \
  --data-urlencode "total_ventas_neta=100000.00" \
  --data-urlencode "total_comprobante=113000.00" \
  --data-urlencode 'informacion_referencia=[{"tipoDoc":"01","numero":"50620032400020536006000100001010000000017100000017","fechaEmision":"2023-10-01T12:00:00","codigo":"03","razon":"Cargo adicional por servicio"}]' \
  --data-urlencode 'detalles=[{"codigoCABYS":"0111100000100","cantidad":1,"unidadMedida":"Sp","detalle":"Honorarios","precioUnitario":100000.00,"montoTotal":100000.00,"subTotal":100000.00,"impuestoAsumidoEmisorFabrica":0.00,"impuestoNeto":13000.00,"montoTotalLinea":113000.00,"impuesto":[{"codigo":"01","codigoTarifa":"08","tarifa":13.00,"monto":13000.00}]}]'
```

#### Respuesta

```json
{
  "resp": {
    "clave": "50620032400310123456700100001010000000017100000017",
    "xml": "PD94bWwgdmVyc2lvbj0iMS4wIi..."
  }
}
```

El XML retornado está en base64 y sin firmar. El siguiente paso es [[Firmado del xml (Factura Electronica, Nota de Credito, Nota de debito)]].
