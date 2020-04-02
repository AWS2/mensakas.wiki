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