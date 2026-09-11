### Actualización a v4.4

El API CRLibre fue actualizado para generar comprobantes electrónicos conforme al esquema **v4.4** del Ministerio de Hacienda de Costa Rica. Esta página resume los cambios que afectan a quienes ya utilizaban versiones anteriores del API.

#### Cambios principales

| Antes (v4.3 o anterior) | Ahora (v4.4) | Notas |
|-------------------------|--------------|-------|
| `codigo_actividad` | `codigo_actividad_emisor` y `codigo_actividad_receptor` | Código de 6 dígitos. Consultar [actividades por código](https://cloud-cube.s3.amazonaws.com/sp5z9nxkd1ra/public/assets/json/actividades_por_codigo.json). En Mensaje Receptor (`gen_xml_mr`) se sigue usando `codigo_actividad`. |
| `medio_pago` (valor único) | `medios_pago` (arreglo JSON) | Hasta 4 medios de pago por comprobante. |
| `infoRefeTipoDoc`, `infoRefeNumero`, etc. | `informacion_referencia` (arreglo JSON) | Soporta múltiples referencias. **Requerido** en Notas de Crédito, Notas de Débito y Factura de Compra. |
| `detalles` con código comercial | `detalles` con `codigoCABYS` | El código CABYS es obligatorio en cada línea. |
| `emisor_tipo_indetif` | `emisor_tipo_identif` | Se corrigió el nombre del parámetro (typo anterior). |
| `nombre_comercial` | `emisor_nombre_comercial` | Usar el prefijo `emisor_`. |
| — | `proveedor_sistemas` | **Nuevo campo requerido** en FE, NC, ND, TE, FEC y FEE. |

#### Nuevos campos opcionales relevantes

* `condicion_venta_otros` — requerido cuando `condicion_venta` es `99`.
* `registrofiscal8707` — registro fiscal del emisor.
* `receptor_otras_senas_extranjero` — dirección del receptor en el extranjero (máx. 300 caracteres).
* `total_serv_no_sujeto`, `total_merc_no_sujeta`, `total_no_sujeto` — totales de montos no sujetos.
* `totalDesgloseImpuesto` — desglose de impuestos a nivel de resumen.
* `total_impuestos_asumidos_fabrica` — impuestos asumidos por el emisor o fabricante.
* `otrosCargos` — arreglo JSON con cargos adicionales (máx. 15).
* `otros` — ahora es un objeto JSON estructurado (no texto libre).

#### Estructura de `medios_pago`

```json
[
  {"tipoMedioPago": "01", "totalMedioPago": 1000.50},
  {"tipoMedioPago": "02", "totalMedioPago": 500.00},
  {"tipoMedioPago": "99", "medioPagoOtros": "Pago personalizado", "totalMedioPago": 250.75}
]
```

* Máximo 4 entradas.
* `medioPagoOtros` es obligatorio cuando `tipoMedioPago` es `99`.

#### Estructura de `informacion_referencia`

```json
[
  {
    "tipoDoc": "01",
    "numero": "50620032400020536006000100001010000000017100000017",
    "fechaEmision": "2023-10-01T12:00:00",
    "codigo": "01",
    "razon": "Corrección de datos"
  }
]
```

Campos opcionales según el caso: `tipoDocOtro` (cuando `tipoDoc` es `99`), `codigoOtro` (cuando `codigo` es `99`).

#### Estructura mínima de `detalles` (línea de detalle)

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

Campos adicionales opcionales por línea: `codigoComercial`, `descuento`, `detalleSurtido`, `baseImponible`, `IVACobradoFabrica`, `exoneracion` dentro de `impuesto`, entre otros. Ver la documentación de cada tipo de comprobante.

#### Rutas del módulo `genXML`

| `r` | Documento | Esquema XML |
|-----|-----------|-------------|
| `gen_xml_fe` | Factura Electrónica | v4.4 |
| `gen_xml_nc` | Nota de Crédito | v4.4 |
| `gen_xml_nd` | Nota de Débito | v4.4 |
| `gen_xml_te` | Tiquete Electrónico | v4.4 |
| `gen_xml_fec` | Factura Electrónica de Compra | v4.4 |
| `gen_xml_fee` | Factura Electrónica de Exportación | v4.4 |
| `gen_xml_mr` | Mensaje Receptor | v4.4 |

#### Firmado de XML

El módulo `firmarXML` (`w=firmarXML`, `r=firmar`) **solo soporta comprobantes v4.4**. Los XML generados con esquemas anteriores ya no pueden firmarse con este módulo.

#### Módulo `crlibreall`

La ruta `r=FE` del módulo todo-en-uno fue actualizada a v4.4. Las rutas `r=NC` y `r=ND` de ese módulo **aún no están migradas**; se recomienda usar `gen_xml_nc` y `gen_xml_nd` directamente.

#### Requisitos técnicos actualizados

* PHP >= 7.4 (extensiones: curl, xml, openssl, mysqli).
* Configuración mediante archivo `.env` en la raíz del proyecto (ver [[Instalación]]).

#### Páginas de documentación actualizadas

* [[Creación de xml Factura Electrónica]]
* [[Creación de xml Nota de Crédito]]
* [[Creación de xml Nota de Debito]]
* [[Firmado del xml (Factura Electronica, Nota de Credito, Nota de debito)]]
* [[Instalación]]
