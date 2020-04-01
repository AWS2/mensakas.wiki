- [Geolocalización](#geolocalización-n)
  * [Localización rider](#localización)
    + [OK Example](#ok-example)
    + [ERROR Example](#error-example)
- [Orders](#orders)
  * [Order](#order)
    + [OK Example Order](#ok-example-order)
    + [ERROR Example Order](#error-example-order)
  * [Order Message](#order-message)
    + [OK Example Message](#ok-example-message)
    + [ERROR Example Message](#error-example-message)
  * [Order Ticket](#order-ticket)
    + [OK Example Ticket](#ok-example-ticket)
    + [ERROR Example Ticket](#error-example-ticket)

# Geolocalización
## Localización
|Endpoint|IN|OUT|
|--------|----------|------------------|
|GET:`/geolocation` |  | **success**: true/false,<br/><br/>   **data**:{<br/> **id**: id de la localización,<br/>  **rider_id**: id del rider al que va asociado,<br/>  **latitude**: latitud para las coordenadas,<br/>  **longitude**: longitud para las coordenadas,<br/> **accuracy**: precisión para la localización,<br/> **speed**: velocidad del rider,<br/>  **created_at**: timestamp hora creación del registro,<br/>  **updated_at**: timestamp ultima modificación<br/> },<br/><br/> **message**: estado de la petición |
|GET:`/geolocation/{id_rider}` | **id_rider**: Id del rider | **success**: true/false,<br/><br/>   **data**:{<br/> **id**: id de la localización,<br/>  **rider_id**: id del rider al que va asociado,<br/>  **latitude**: latitud para las coordenadas,<br/>  **longitude**: longitud para las coordenadas,<br/> **accuracy**: precisión para la localización,<br/> **speed**: velocidad del rider,<br/>  **created_at**: timestamp hora creación del registro,<br/>  **updated_at**: timestamp ultima modificación<br/> },<br/><br/> **message**: estado de la petición |

### OK Example
|REQUEST|RESPONSE|
|-------|--------|
|GET:`/geolocation` | {"success":true,"data":[{"id":109,"rider_id":2,"latitude":"41.59115890","longitude":"1.52086240","accuracy":"39.90","speed":60,"created_at":"2020-03-25 18:38:23","updated_at":"2020-04-01 12:27:07"},{"id":113,"rider_id":5,"latitude":null,"longitude":null,"accuracy":"39.90","speed":60,"created_at":"2020-03-25 19:13:43","updated_at":"2020-03-31 22:54:06"},"message":"The location of all riders" |
|GET:`/geolocation/2` | {"success":true,"data:[{"id":109,"rider_id":2,"latitude":"41.59115890","longitude":"1.52086240","accuracy":"39.90","speed":60,"created_at":"2020-03-25 18:38:23","updated_at":"2020-04-01 12:22:27"}],"message":"The rider has location"} |

### ERROR Example
|REQUEST|RESPONSE|
|-------|--------|
|GET:`/geolocation` | {"success":false,"data":"Empty","message":"No data found"} |
|GET:`/geolocation/1234` | {"success":false,"data":"Empty","message":"The rider has no location"} |


# Orders
## Order
|Endpoint|IN|OUT|
|--------|----------|------------------|
|GET:`/order` |  | **success**: true/false,<br/><br/>   **data**:{<br/> **id**: id de la order,<br/>  **order_status_id**: id del status al que va asociado,<br/>  **payment_id**: id del payment al que va asociado,<br/>  **comanda_id**: id de la comanda al que va asociado,<br/> **estimate_time**: tiempo estimado para la recogida,<br/>  **created_at**: timestamp hora creación del registro,<br/>  **updated_at**: timestamp ultima modificación<br/> },<br/><br/> **message**: estado de la petición |
|GET:`/order/{id}` | **id**: Id del order | **success**: true/false,<br/><br/>   **data**:{<br/> **id**: id de la order,<br/>  **order_status_id**: id del status al que va asociado,<br/>  **payment_id**: id del payment al que va asociado,<br/>  **comanda_id**: id de la comanda al que va asociado,<br/> **estimate_time**: tiempo estimado para la recogida,<br/>  **created_at**: timestamp hora creación del registro,<br/>  **updated_at**: timestamp ultima modificación<br/> },<br/><br/> **message**: estado de la petición |

### OK Example Order
|REQUEST|RESPONSE|
|-------|--------|
|GET:`/order` | {"success":true,<br/><br/>"data":[{"id":4,"order_status_id":4,"payment_id":4,"comanda_id":6,"estimate_time":"03:58:00","created_at":"2020-03-25 18:38:23","updated_at":"2020-04-01 12:27:07"},{"id":5,"order_status_id":5,"payment_id":5,"comanda_id":7,"estimate_time":"08:45:30","created_at":"2020-03-25 18:38:23","updated_at":"2020-04-01 12:27:07"}],<br/><br/>"message":"Orders retrieved successfully."} |
|GET:`/order/2` | {"success":true,<br/><br/>"data:[{"id":2,"order_status_id":2,"payment_id":2,"comanda_id":3,"estimate_time":"13:58:00","created_at":"2020-03-25 18:38:23","updated_at":"2020-04-01 12:27:07"}],<br/><br/>"message":"Order retrieved successfully."} |

### ERROR Example Order
|REQUEST|RESPONSE|
|-------|--------|
|GET:`/order` | {"success":false,<br/><br/>"data":"Empty",<br/><br/>"message":"No data found"} |
|GET:`/order/1234` | {"success":false,<br/><br/>"data":"Empty",<br/><br/>"message":"Order not found."} |

## Order Message
|Endpoint|IN|OUT|
|--------|----------|------------------|
|GET:`/order/{id}/message` | **id**: Id del order | **success**: true/false,<br/><br/>   **data**:{<br/> **id**: id de la order,<br/>  **order_status_id**: id del status al que va asociado,<br/>  **payment_id**: id del payment al que va asociado,<br/>  **comanda_id**: id de la comanda al que va asociado,<br/> **estimate_time**: tiempo estimado para la recogida,<br/>  **created_at**: timestamp hora creación del registro,<br/>  **updated_at**: timestamp ultima modificación<br/> },<br/><br/> **message_order**: mensaje de la comanda al que va asociado<br/><br/> **message**: estado de la petición |
|PUT:`/order/{id}/message` | **id**: Id del order , **message**: mensaje para añadir | **success**: true/false,<br/><br/>**message**: estado de la petición |

### OK Example Message
|REQUEST|RESPONSE|
|-------|--------|
|GET:`/order/4/message` | {"success":true,<br/><br/>"data":[{"id":4,"order_status_id":4,"payment_id":4,"comanda_id":6,"estimate_time":"03:58:00","created_at":"2020-03-25 18:38:23","updated_at":"2020-04-01 12:27:07"}],<br/><br/>message_order: "56 / asd / qweqwe / 234",<br/><br/>"message":"Orders retrieved successfully."} |
|PUT:`/order/4/message?message='Se retrasa 10 minutos.'` | {"success":true,<br/><br/>"message":"Updated successfully."} |

### ERROR Example Message
|REQUEST|RESPONSE|
|-------|--------|
|GET:`/order/345/message` | {"success":false,<br/><br/>"data":"Empty",<br/><br/>"message":"No data found"} |
|PUT:`/order/645/message?message=''` | {"success":false,<br/><br/>"message":"Message null."} |

## Order Ticket
|Endpoint|IN|OUT|
|--------|----------|------------------|
|GET:`/order/{id}/ticket` | **id**: Id del order | **success**: true/false,<br/><br/>   **data**:{<br/> **id**: id de la order,<br/>  **order_status_id**: id del status al que va asociado,<br/>  **payment_id**: id del payment al que va asociado,<br/>  **comanda_id**: id de la comanda al que va asociado,<br/> **estimate_time**: tiempo estimado para la recogida,<br/>  **created_at**: timestamp hora creación del registro,<br/>  **updated_at**: timestamp ultima modificación<br/> },<br/><br/> **ticket**: json con toda la información de la order (Productos, precio, etc...) <br/><br/> **customer_email**: Email del customer relacionado a la order <br/><br/> **message**: estado de la petición |

### OK Example Ticket
|REQUEST|RESPONSE|
|-------|--------|
|GET:`/order/4/ticket` | {"success":true,<br/><br/>"data":[{"id":4,"order_status_id":4,"payment_id":4,"comanda_id":6,"estimate_time":"03:58:00","created_at":"2020-03-25 18:38:23","updated_at":"2020-04-01 12:27:07"}],<br/><br/>ticket: "{"business": {"name": "restaurante2", "address": "c/123"}, "customer": {"mail": "test@test.com", "address": "C/324"}, "products": [{"product": {"name": "hamburguesa", "price": "10", "extras": [{"product": {"name": "queso", "price": "1"}}, {"product": {"name": "tomate", "price": "1"}}]}}, {"product": {"name": "agua", "price": "1"}}]}",<br/><br/>"customer_email": "example.lorente@gmail.net",<br/><br/>"message":"Ticket retrieved successfully."} |

### ERROR Example Ticket
|REQUEST|RESPONSE|
|-------|--------|
|GET:`/order/345/ticket` | {"success":false,<br/><br/>"data":"Empty",<br/><br/>"message":"Order not found."} |
