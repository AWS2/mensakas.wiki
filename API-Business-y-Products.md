- [API Business and Products](#api-business-and-products)
  * [Business](#business)
    + [OK Example Business](#ok-example)
    + [ERROR Example Business](#error-example)
  * [Products](#products)
    + [OK Example Products](#ok-example)
    + [ERROR Example Products](#error-example)
# API Business and Products
## Business
| Endpoint | IN | OUT |
| ------------- | ------------- | ------------- |
| POST: api/business | Campos para crear nuevo producto | **message**: Confirmación de creación, <br><br> **status**: Código de estado |
| GET: api/business |  | **IF NOT OK**: <br> json[<br>**success**: false,<br>**data**: Empty,<br> **message**: Business not found],<br> **status**: 200 <br><br> **IF OK**:<br> json[<br> **success**: true, <br> **data**: Todos los business, <br> **message**: Business retrieved successfully], <br> **status**: 200 |
| GET: api/businesses/filter/{column}/{value} | **column**: Columna por la que filtrar, <br> **value**: Valor por el que buscar | **IF NOT OK**:<br> Columna no existe -> json[<br> **status**:404, <br> **msg**: La columna buscada no existe],<br> Business no existe ->json[<br> **status**: 404, <br> **msg**: El business no lo ha encontrado <br><br> **IF OK**: <br> json[<br> **status**:200, <br> **msg**: OK, <br> **business**: Información de los businesses] |
| GET: api/businesses/zipcode/{zipcode} | **zipcode**: Código postal | **IF NOT OK**: <br> json[<br> **status**: 404, <br> **msg**: No coincidencias con ese zipcode] <br><br> **IF OK**:<br> json[<br>**status**: 200, <br> **msg**: OK,<br> Información del business]
| PATCH: api/businesses/{business_id}/order/{order_id} | **request**: Hora + mensaje <br> **business_id**: ID del business, <br> **order_id**: ID del pedido | **IF NOT OK**:<br> json[<br> **status**: 404, <br> **msg**: Motivo de porque no se acepta] <br> json[<br> **status**: 204, <br> **msg**: Motivo de porque no se acepta] <br> json[<br> **status**: 204, <br> **msg**: Motivo de porque no se acepta] <br><br> **IF OK**:<br> json[<br> **status**: 200, <br> **msg**: Pedido aceptado, <br> **text**: Waiting the rider, <br> **delivery_time**: Tiempo estimado, <br> **new_message**: Mensajes nuevos, sino los hay, saldrá un texto por defecto, <br> **new_status**: El status nuevo] |
| PUT: api/business/{business}  | **request**: Campos que se van a modificar, <br><br>  **business**: ID de business| **message**: Estado de la actualización, <br><br>  **state**: Codigo de estado |
| DELETE: api/business/{business}  | **id**: ID de business| **message**: Confirmacion de eliminación |

## OK Example
| REQUEST | RESPONSE |
| ------------- | ------------- |
| GET: api/business | {"success":true,"data":[{"id":1,"name":"Hagenes, Renner and Smith","phone":916623479,"logo":"https:\/\/picsum.photos\/200\/100","image":"https:\/\/picsum.photos\/600\/300","active":true,"created_at":"2020-04-03 15:06:30","updated_at":"2020-04-03 15:06:30","business_addresses":{"city":"Hadleymouth","zip_code":2077,"street":"33119 Rogelio Turnpike Apt. 670","number":5}},{"id":2,"name":"Lemke, McDermott and Leuschke","phone":976384448,"logo":"https:\/\/picsum.photos\/200\/100","image":"https:\/\/picsum.photos\/600\/300","active":false,"created_at":"2020-04-03 15:06:30","updated_at":"2020-04-03 15:06:30","business_addresses":{"city":"New Carsonmouth","zip_code":3422,"street":"95011 Hill Squares Apt. 716","number":8}},{"id":3,"name":"Franecki, Vandervort and Blick","phone":965043849,"logo":"https:\/\/picsum.photos\/200\/100","image":"https:\/\/picsum.photos\/600\/300","active":false,"created_at":"2020-04-03 15:06:30","updated_at":"2020-04-03 15:06:30","business_addresses":{"city":"East Ociemouth","zip_code":1902,"street":"9547 Robbie Meadow","number":4}},{"id":4,"name":"Kub and Sons","phone":980349800,"logo":"https:\/\/picsum.photos\/200\/100","image":"https:\/\/picsum.photos\/600\/300","active":true,"created_at":"2020-04-03 15:06:30","updated_at":"2020-04-03 15:06:30","business_addresses":{"city":"Lake Queen","zip_code":6719,"street":"5410 Erdman Mission","number":9}},{"id":5,"name":"Moen Inc","phone":968957047,"logo":"https:\/\/picsum.photos\/200\/100","image":"https:\/\/picsum.photos\/600\/300","active":false,"created_at":"2020-04-03 15:06:30","updated_at":"2020-04-03 15:06:30","business_addresses":{"city":"West Jarredchester","zip_code":8990,"street":"89767 McClure Shoals","number":1}},{"id":6,"name":"Ledner LLC","phone":998528726,"logo":"https:\/\/picsum.photos\/200\/100","image":"https:\/\/picsum.photos\/600\/300","active":false,"created_at":"2020-04-03 15:06:30","updated_at":"2020-04-03 15:06:30","business_addresses":{"city":"Binsville","zip_code":2817,"street":"60709 Kennith Coves Suite 168","number":8}},{"id":7,"name":"Wehner-Adams","phone":998974677,"logo":"https:\/\/picsum.photos\/200\/100","image":"https:\/\/picsum.photos\/600\/300","active":false,"created_at":"2020-04-03 15:06:30","updated_at":"2020-04-03 15:06:30","business_addresses":{"city":"New Andreshire","zip_code":7913,"street":"47901 Pollich Dam Suite 456","number":1}},{"id":8,"name":"Nicolas, Buckridge and Carroll","phone":926729939,"logo":"https:\/\/picsum.photos\/200\/100","image":"https:\/\/picsum.photos\/600\/300","active":true,"created_at":"2020-04-03 15:06:30","updated_at":"2020-04-03 15:06:30","business_addresses":{"city":"Lake Adrien","zip_code":7918,"street":"64525 Abraham Run","number":1}},{"id":9,"name":"Schmidt-Nolan","phone":992007015,"logo":"https:\/\/picsum.photos\/200\/100","image":"https:\/\/picsum.photos\/600\/300","active":false,"created_at":"2020-04-03 15:06:30","updated_at":"2020-04-03 15:06:30","business_addresses":{"city":"South Shanietown","zip_code":8270,"street":"94009 Eloisa Greens","number":9}},{"id":10,"name":"Steuber PLC","phone":964209251,"logo":"https:\/\/picsum.photos\/200\/100","image":"https:\/\/picsum.photos\/600\/300","active":false,"created_at":"2020-04-03 15:06:30","updated_at":"2020-04-03 15:06:30","business_addresses":{"city":"Harveytown","zip_code":8147,"street":"516 Kunze Courts","number":1}}],"message":"Business retrieved successfully."} |
| GET: api/business |  {"success":true,"data":{"id":1,"name":"Hagenes, Renner and Smith","phone":916623479,"logo":"https:\/\/picsum.photos\/200\/100","image":"https:\/\/picsum.photos\/600\/300","active":true,"created_at":"2020-04-03 15:06:30","updated_at":"2020-04-03 15:06:30","schedules":[{"day":3,"open_1":"09:00:00","close_1":"15:00:00","open_2":"20:00:00","close_2":"23:30:00"}],"business_addresses":{"city":"Hadleymouth","zip_code":2077,"street":"33119 Rogelio Turnpike Apt. 670","number":5}},"message":"Business retrieved successfully."} |
| GET: api/businesses/zipcode/{zipcode} | {"status":200,"msg":"OK","businesses":[{"id":1,"name":"Hagenes, Renner and Smith","phone":916623479,"logo":"https:\/\/picsum.photos\/200\/100","image":"https:\/\/picsum.photos\/600\/300","active":true,"business_id":1,"city":"Hadleymouth","zip_code":2077,"street":"33119 Rogelio Turnpike Apt. 670","number":5}]} |

## ERROR Example
| REQUEST | RESPONSE |
| ------------- | ------------- |
| GET: api/business/908 | {"success":false,"data":"Empty","message":"Business not found."} |
| GET: api/businesses/zipcode/00000 | {"status":404,"msg":"No businesses found on zipcode 00000"} |


## Products
| Endpoint | IN | OUT |
| ------------- | ------------- | ------------- |
| GET: api/products |  | **status**: 200, <br><br> **msg**: OK, <br><br> **products**: Todos los productos |
| GET: api/businesses/{id}/products  | **id**: ID de business| **status**: 200, <br><br> **msg**: OK, <br><br> **products**: Todos los productos del business seleccionado |
| POST: api/products | **request**: Campos para crear nuevo producto | **status**: Código de estado, <br><br> **msg**: Mensaje del estado |
| DELETE: api/products/{products} | **id**: ID del producto | **status**: código de estado, <br><br> **msg**: Mensaje de estado |
| PUT: api/products/{product} | **request**: Campos que se van a modificar, <br><br> **id**: ID del producto | **status**: Código de estado, <br><br> **msg**: Mensaje de estado |
| GET: api/products/{product} | **id**: ID del producto | **status**: Código de estado, <br><br> **msg**: Mensaje de estado, <br><br> **product**: Información del producto |


### OK Example
| REQUEST | RESPONSE |
| ------------- | ------------- |
| GET: api/products/1? | {"status":200,"msg":"OK","product":{"id":1,"business_id":7,"price":"299.10","avalible":true,"image":"https:\/\/lorempixel.com\/640\/480\/?13920","main_product_id":null,"name":"Hamburguesa","description":"Con queso"}} |


### ERROR Example
| REQUEST | RESPONSE |
| ------------- | ------------- |
| GET: api/products/1? | {"status":404,"msg":"Product 858 doesn't exist"} |