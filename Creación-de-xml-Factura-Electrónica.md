### Creación de xml Factura Electrónica (v4.4)

Genera un XML de Factura Electrónica conforme al esquema v4.4 de Hacienda.

**Módulo:** `w=genXML` · **Ruta:** `r=gen_xml_fe`

La respuesta incluye `clave` y `xml` (XML sin firmar, codificado en base64). El XML debe firmarse antes de enviarse a Hacienda.

Para conocer los cambios respecto a versiones anteriores, consulte [[Actualización a v4.4]].

#### Parámetros requeridos

| Parámetro | Descripción |
|-----------|-------------|
| `clave` | Clave de 50 dígitos (ver [[Creación de Clave para los XML de Factura Electrónica]]) |
| `proveedor_sistemas` | Identificación del proveedor de sistemas |
| `codigo_actividad_emisor` | Código de actividad económica del emisor (6 dígitos) |
| `consecutivo` | Número consecutivo de 20 dígitos |
| `fecha_emision` | Formato `YYYY-MM-DDThh:mm:ss` (ej. `2024-02-07T12:00:00`) |
| `emisor_nombre` | Nombre del emisor |
| `emisor_tipo_identif` | Tipo de identificación del emisor (`01` física, `02` jurídica, etc.) |
| `emisor_num_identif` | Número de identificación del emisor |
| `emisor_provincia`, `emisor_canton`, `emisor_distrito` | Ubicación del emisor |
| `emisor_otras_senas` | Otras señas del emisor |
| `emisor_email` | Correo del emisor |
| `receptor_nombre` | Nombre del receptor |
| `receptor_tipo_identif` | Tipo de identificación del receptor |
| `receptor_num_identif` | Número de identificación del receptor |
| `condicion_venta` | Código de condición de venta |
| `medios_pago` | Arreglo JSON de medios de pago (ver abajo) |
| `cod_moneda` | Código de moneda (ej. `CRC`, `USD`) |
| `tipo_cambio` | Tipo de cambio |
| `total_ventas` | Total de ventas |
| `total_ventas_neta` | Total de ventas netas |
| `total_comprobante` | Total del comprobante |
| `detalles` | Arreglo JSON de líneas de detalle (ver abajo) |

#### Parámetros opcionales destacados

| Parámetro | Descripción |
|-----------|-------------|
| `codigo_actividad_receptor` | Código de actividad del receptor (6 dígitos) |
| `emisor_nombre_comercial` | Nombre comercial del emisor |
| `emisor_barrio` | Barrio del emisor |
| `emisor_cod_pais_tel`, `emisor_tel` | Teléfono del emisor |
| `receptor_nombre_comercial` | Nombre comercial del receptor |
| `receptor_provincia`, `receptor_canton`, `receptor_distrito`, `receptor_barrio`, `receptor_otras_senas` | Ubicación del receptor |
| `receptor_otras_senas_extranjero` | Dirección en el extranjero (máx. 300 caracteres) |
| `receptor_cod_pais_tel`, `receptor_tel`, `receptor_email` | Contacto del receptor |
| `registrofiscal8707` | Registro fiscal 8707 del emisor |
| `condicion_venta_otros` | Descripción cuando `condicion_venta` es `99` |
| `plazo_credito` | Plazo de crédito en días (por defecto `0`) |
| `total_serv_gravados`, `total_serv_exentos`, `total_serv_exonerados`, `total_serv_no_sujeto` | Totales de servicios |
| `total_merc_gravada`, `total_merc_exenta`, `total_merc_exonerada`, `total_merc_no_sujeta` | Totales de mercancías |
| `total_gravados`, `total_exento`, `total_exonerado`, `total_no_sujeto` | Totales generales |
| `total_descuentos` | Total de descuentos |
| `totalDesgloseImpuesto` | Desglose de impuestos (arreglo JSON) |
| `total_impuestos` | Total de impuestos |
| `total_impuestos_asumidos_fabrica` | Impuestos asumidos por emisor/fabricante |
| `totalIVADevuelto` | IVA devuelto (por defecto `0`) |
| `totalOtrosCargos` | Total de otros cargos |
| `otros` | Información adicional (objeto JSON) |
| `informacion_referencia` | Referencias a otros documentos (arreglo JSON, opcional en FE) |
| `otrosCargos` | Cargos adicionales (arreglo JSON, máx. 15) |

#### Estructura de `medios_pago`

```json
[
  {"tipoMedioPago": "01", "totalMedioPago": 1000.00}
]
```

Hasta 4 medios de pago. Si `tipoMedioPago` es `99`, incluir `medioPagoOtros`.

#### Estructura mínima de `detalles`

```json
[
  {
    "codigoCABYS": "0111100000100",
    "cantidad": 1,
    "unidadMedida": "Unid",
    "detalle": "Producto de ejemplo",
    "precioUnitario": 100.00,
    "montoTotal": 100.00,
    "subTotal": 100.00,
    "impuestoAsumidoEmisorFabrica": 0.00,
    "impuestoNeto": 13.00,
    "montoTotalLinea": 113.00,
    "impuesto": [
      {"codigo": "01", "codigoTarifa": "08", "tarifa": 13.00, "monto": 13.00}
    ]
  }
]
```

Cada línea admite campos adicionales: `codigoComercial`, `descuento`, `detalleSurtido`, `baseImponible`, `IVACobradoFabrica`, `exoneracion` dentro de `impuesto`, entre otros.

#### Ejemplo POST

```bash
curl --request POST \
  --url https://api-demo.crlibre.org/api.php \
  --header "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "w=genXML" \
  --data-urlencode "r=gen_xml_fe" \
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
  --data-urlencode 'medios_pago=[{"tipoMedioPago":"01","totalMedioPago":1000.00}]' \
  --data-urlencode "cod_moneda=CRC" \
  --data-urlencode "tipo_cambio=1.00" \
  --data-urlencode "total_ventas=1000.00" \
  --data-urlencode "total_ventas_neta=1000.00" \
  --data-urlencode "total_comprobante=1000.00" \
  --data-urlencode 'detalles=[{"codigoCABYS":"0111100000100","cantidad":1,"unidadMedida":"Unid","detalle":"Producto","precioUnitario":100.00,"montoTotal":100.00,"subTotal":100.00,"impuestoAsumidoEmisorFabrica":0.00,"impuestoNeto":13.00,"montoTotalLinea":113.00,"impuesto":[{"codigo":"01","codigoTarifa":"08","tarifa":13.00,"monto":13.00}]}]'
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
