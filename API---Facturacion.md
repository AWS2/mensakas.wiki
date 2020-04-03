- [Facturación](#facturaci-n)
  * [Rate](#rate)
    + [OK Example](#ok-example)
    + [ERROR Example](#error-example)
  * [Invoice](#invoice)
    + [OK Example](#ok-example-1)
    + [ERROR Example](#error-example-1)

# Facturación 
## Rate 
|Endpoint|IN|OUT|
|--------|----------|------------------|
|GET:`/business/{businessId}/rate`|**businessId**: Id del business|**status**: código de estado de la petición,<br/><br/>   **message**: estado de la petición,<br/><br/>  **data**:{<br/> **id**: id del registro,<br/>  **business_id**: id del business que pertenece,<br/>  **fixed_rate**: cantidad fija que se cobra por pedido,<br/>  **percentage_rate**: porcentaje que se cobra de cada pedido,<br/>  **created_at**: timestamp hora creación del registro,<br/>  **updated_at**: timestamp ultima modificación<br/> } |
|PUT:`/business/rate`|**business_id**: Id del business, <br/><br/>  **fixed_rate**: Comisión fija que queremos asignar, <br/><br/>  **percentage_rate**: Comisión porcentual que queremos asigna <br/> <br/> |**status**: código de estado de la petición, <br/><br/>  **message**: estado de la petición,<br/> <br/> **data**:{<br/>  **id**: id del registro, <br/> **business_id**: id del business que pertenece,<br/>  **fixed_rate**: cantidad fija que se cobra por pedido, <br/> **percentage_rate**: porcentaje que se cobra de cada pedido, <br/> **created_at**: timestamp hora creación del registro, <br/> **updated_at**: timestamp ultima modificación<br/> } |

### OK Example
|REQUEST|RESPONSE|
|-------|--------|
|GET:`/business/1/rate`|`{"status":"200","message":"OK","data":{"id":8,"business_id":1,"fixed_rate":"6.00","percentage_rate":"2.50","created_at":"2020-03-29 16:19:59","updated_at":"2020-03-29 17:23:39"}}`|
|PUT: `/business/rate?business_id=2&fixed_rate=5&percentage_rate=2.5`| `{"status":"200","message":"OK","data":{"id":10,"business_id":2,"fixed_rate":"5","percentage_rate":"2.5","created_at":"2020-03-29 17:23:51","updated_at":"2020-03-31 16:04:52"}}`|


### ERROR Example
|REQUEST|RESPONSE|
|-------|--------|
|GET:`/business/100/rate`|`{"status":"404","message":"Not found","data":"{}"}`|
|PUT: `/business/rate?business_id=2&fixed_rate=1000&percentage_rate=2.5`| `{"status":"400","message":"Bad Request","data":{"fixed_rate":["The fixed rate may not be greater than 99."]}}`|
|PUT:`/business/rate?business_id=200&fixed_rate=10&percentage_rate=2.5`|`{"status":"404","message":"There is no business with this ID","data":"{}"}`

## Invoice
|Endpoint|IN|OUT|
|--------|----------|------------------|
|GET:`business/{businessId}/invoice`|**businessId**: Id del business|**status**: código de estado de la petición,<br/><br/>   **message**: estado de la petición,<br/><br/>  **data**:{ [<br/> **id**: id del registro,<br/>  **business_id**: id del business que pertenece,<br/>  **status**: estado de la factura,<br/>  **amount**: cuantia de la factura<br/>  **created_at**: timestamp hora creación del registro,<br/>  **updated_at**: timestamp ultima modificación<br/> ]} |
|GET:`invoice/{invoiceId}`|**invoiceId**: Id de la factura|**status**: código de estado de la petición,<br/><br/>   **message**: estado de la petición,<br/><br/>  **data**:{ <br/> **id**: id del registro,<br/>  **business_id**: id del business que pertenece,<br/>  **status**: estado de la factura,<br/>  **amount**: cuantia de la factura<br/>  **created_at**: timestamp hora creación del registro,<br/>  **updated_at**: timestamp ultima modificación<br/> } |
|PATCH:`invoice/{invoiceId}`|**invoiceId**: Id de la factura<br/> **status**: Nuevo estado|**status**: código de estado de la petición,<br/><br/>   **message**: estado de la petición,<br/><br/>  **data**:{ <br/> **id**: id del registro,<br/>  **business_id**: id del business que pertenece,<br/>  **status**: estado de la factura,<br/>  **amount**: cuantia de la factura<br/>  **created_at**: timestamp hora creación del registro,<br/>  **updated_at**: timestamp ultima modificación<br/> } |
|POST:`business/{businessId}/invoice`|**businessId**: Id del business<br/>**orderAmount**: cuantía total del pedido<br/> **status**: Nuevo estado|**status**: código de estado de la petición,<br/><br/>   **message**: estado de la petición,<br/><br/>  **data**:{ <br/> **id**: id del registro,<br/>  **business_id**: id del business que pertenece,<br/>  **status**: estado de la factura,<br/>  **amount**: cuantia de la factura<br/>  **created_at**: timestamp hora creación del registro,<br/>  **updated_at**: timestamp ultima modificación<br/> } |

### OK Example
|REQUEST|RESPONSE|
|-------|--------|
|GET:`/business/1/invoice`|`{"status":"200","message":"OK","data":[{"id":10,"business_id":1,"status":"UNPAID","amount":"5.18","created_at":"2020-03-29 16:23:28","updated_at":"2020-03-29 17:38:50"},{"id":11,"business_id":1,"status":"UNPIED","amount":"6.60","created_at":"2020-03-29 16:23:28","updated_at":"2020-03-29 16:23:28"}]}`|
|GET:`invoice/10`| `{"status":"200","message":"OK","data":{"id":10,"business_id":1,"status":"UNPAID","amount":"5.18","created_at":"2020-03-29 16:23:28","updated_at":"2020-03-29 17:38:50"}}`|
|PATCH:`/invoice/10?status=UNPAID`| `{"status":"200","message":"OK","data":{"id":10,"business_id":1,"status":"UNPAID","amount":"5.18","created_at":"2020-03-29 16:23:28","updated_at":"2020-03-29 17:38:50"}}`|
|POST:`/business/2/invoice?orderAmount=14`| `{"status":"200","message":"OK","data":{"business_id":2,"amount":5.35,"status":"UNPAID","updated_at":"2020-03-31 16:55:44","created_at":"2020-03-31 16:55:44","id":15}}`|

### ERROR Example
|REQUEST|RESPONSE|
|-------|--------|
|GET:`/business/100/invoice`|`{"status":"404","message":"Not found","data":"{}"}`|
|GET: `/invoice/100`| `{"status":"404","message":"Not found","data":"{}"}`|
|PATCH:`/invoice/10?status=TEST`| `{"status":"400","message":"Bad Request","data":{"status":["The selected status is invalid."]}}`|
|PATCH:`/invoice/100?status=UNPAID`| `{"status":"404","message":"Not found","data":"{}"}`|
|POST:`/business/100/invoice?orderAmount=10` |`{"status":"404","message":"Not found","data":"{}"}`|

