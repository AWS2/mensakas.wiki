- [Geolocalización](#geolocalización-n)
  * [Localización rider](#localización)
    + [OK Example](#ok-example)
    + [ERROR Example](#error-example)
  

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

