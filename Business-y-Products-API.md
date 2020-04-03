- [Products](#Products)
  * [Products1](#Products)
    + [OK Example Products](#ok-example-products)
    + [ERROR Example Products](#error-example-products)
  * [Bussines](#order-message)
    + [OK Example Bussines](#ok-example-bussines)
    + [ERROR Example Bussines](#error-example-bussines)


**BUSINESS**
| Endpoint | IN | OUT |
| ------------- | ------------- | ------------- |
| POST: api/business | Campos para crear nuevo producto | **message**: Confirmacion de creacion, <br><br> **status**: Codigo de estado |
| GET: api/business |  | **IF NOT OK**: <br> json[<br>**success**: false,<br>**data**: Empty,<br> **message**: Business not found],<br> **status**: 200 <br><br> **IF OK**:<br> json[<br> **success**: true, <br> **data**: Todos los business, <br> **message**: Business retrieved successfully], <br> **status**: 200 |
| GET: api/businesses/filter/{column}/{value} | **column**: Columna por la que filtrar, <br> **value**: Valor por el que buscar | **IF NOT OK**:<br> Columna no existe -> json[<br> **status**:404, <br> **msg**: La columna buscada no existe],<br> Business no existe ->json[<br> **status**: 404, <br> **msg**: El business no lo ha encontrado <br><br> **IF OK**: <br> json[<br> **status**:200, <br> **msg**: OK, <br> **business**: Información de los businesses] |
| GET: api/businesses/zipcode/{zipcode} | **zipcode**: Codigo postal | **IF NOT OK**: <br> json[<br> **status**: 404, <br> **msg**: No coincidencias con ese zipcode] <br><br> **IF OK**:<br> json[<br>**status**: 200, <br> **msg**: OK,<br> Información del business]
| PATCH: api/businesses/{business_id}/order/{order_id} | **request**: Hora + mensaje <br> **business_id**: ID del business, <br> **order_id**: ID del pedido | **IF NOT OK**:<br> json[<br> **status**: 404, <br> **msg**: Motivo de porque no se accepta] <br> json[<br> **status**: 204, <br> **msg**: Motivo de porque no se accepta] <br> json[<br> **status**: 204, <br> **msg**: Motivo de porque no se accepta] <br><br> **IF OK**:<br> json[<br> **status**: 200, <br> **msg**: Pedido acceptado, <br> **text**: Waiting the rider, <br> **delivery_time**: Tiempo estimado, <br> **new_message**: Mensajes nuevos, sino los hay, saldre un texto por defecto, <br> **new_status**: El status nuevo] |
| PUT: api/business/{business}  | **request**: Campos que se van a modificar, <br><br>  **business**: ID de business| **message**: Estado de la actualizacion, <br><br>  **state**: Codigo de estado |
| DELETE: api/business/{business}  | **id**: ID de business| **message**: Confirmacion de eliminación |

**PRODUCTS**
| Endpoint | IN | OUT |
| ------------- | ------------- | ------------- |
| GET: api/products |  | **status**: 200, <br><br> **msg**: OK, <br><br> **products**: Todos los productos |
| GET: api/businesses/{id}/products  | **id**: ID de business| **status**: 200, <br><br> **msg**: OK, <br><br> **products**: Todos los productos del business selecionado |
| POST: api/products | **request**: Campos para crear nuevo producto | **status**: Codigo de estado, <br><br> **msg**: Mensaje de del estado |
| DELETE: api/products/{products} | **id**: ID del producto | **status**: codigo de estado, <br><br> **msg**: Mensaje de estado |
| PUT: api/products/{product} | **request**: Campos que se vana  modificar, <br><br> **id**: ID del producto | **status**: Codigo de estado, <br><br> **msg**: Mensaje de estado |
| GET: api/products/{product} | **id**: ID del producto | **status**: Codigo de estado, <br><br> **msg**: Mensaje de estado, <br><br> **product**: Todo el contenido del producto |