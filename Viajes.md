# Viajes

## Consulta de alternativa de viajes para ir a destino

Consulta de opciones de camino para llegar a destino por parte del pasajero.

**URL** : `/api/v1/routes`

**Method** : `POST`

**Body**

```json
{
        "passenger_id": 211,
	"latitude_origin" : "-34.603611",
	"longitude_origin" : "-58.381668",
	"latitude_destination" : "-34.608055",
	"longitude_destination":"-58.370277"
}
```

**Espcificacion de campos** 

Nombre | Tipo | Requerido
---|:---:|---
passenger_id | `integer` | Si
latitude_origin | `string` | Si
longitude_origin | `string` | Si
latitude_destination | `string` | Si
longitude_destination | `string` | Si


**Success Response**

**Condition** : Si google puede encontrar alternativas de rutas.

**Code** : `200`

**Content example**

```json
{
    "routes": [
        {
            "overview_polyline": {
                "points": "loerElticJ?y@Bo@J]s@aZ_@sPi@ePGcCpDMbCIzCGfEIb@F~@ElANF\\Zr@l@n@"
            },
            "warnings": [],
            "bounds": {
                "northeast": {
                    "lat": -34.6030004,
                    "lng": -58.37021610000001
                },
                "southwest": {
                    "lat": -34.607626,
                    "lng": -58.38167070000001
                }
            },
            "waypoint_order": [],
            "summary": "Av. Corrientes and Av. Leandro N. Alem",
            "copyrights": "Map data ©2017 Google",
            "legs": [
                {
                    "distance": {
                        "text": "1.6 km",
                        "value": 1580
                    },
                    "traffic_speed_entry": [],
                    "end_address": "Av. Rivadavia 251-299, C1002 CABA, Argentina",
                    "via_waypoint": [],
                    "start_address": "Av. Corrientes 1032-1080, Buenos Aires, Argentina",
                    "start_location": {
                        "lat": -34.6035896,
                        "lng": -58.38167070000001
                    },
                    "steps": [
                        {
                            "html_instructions": "Head <b>east</b> on <b>Av. Corrientes</b> toward <b>Av. 9 de Julio</b>",
                            "distance": {
                                "text": "1.0 km",
                                "value": 1033
                            },
                            "travel_mode": "DRIVING",
                            "start_location": {
                                "lat": -34.6035896,
                                "lng": -58.38167070000001
                            },
                            "polyline": {
                                "points": "loerElticJ?EAU@Q?K?GBg@DODMEyAKuEOuGQ{GQ_HMsGUqGSsGAy@EiA"
                            },
                            "duration": {
                                "text": "3 mins",
                                "value": 189
                            },
                            "end_location": {
                                "lat": -34.6030004,
                                "lng": -58.37043109999999
                            }
                        },
                        {
                            "html_instructions": "Turn <b>right</b> onto <b>Av. Leandro N. Alem</b>",
                            "distance": {
                                "text": "0.4 km",
                                "value": 370
                            },
                            "travel_mode": "DRIVING",
                            "maneuver": "turn-right",
                            "start_location": {
                                "lat": -34.6030004,
                                "lng": -58.37043109999999
                            },
                            "polyline": {
                                "points": "vkerEdngcJp@C~BIx@EhACdBCt@CjAAzBG"
                            },
                            "duration": {
                                "text": "2 mins",
                                "value": 100
                            },
                            "end_location": {
                                "lat": -34.6063257,
                                "lng": -58.37021610000001
                            }
                        },
                        {
                            "html_instructions": "Slight <b>right</b> to stay on <b>Av. Leandro N. Alem</b>",
                            "distance": {
                                "text": "0.1 km",
                                "value": 101
                            },
                            "travel_mode": "DRIVING",
                            "maneuver": "turn-slight-right",
                            "start_location": {
                                "lat": -34.6063257,
                                "lng": -58.37021610000001
                            },
                            "polyline": {
                                "points": "p`frEzlgcJNDR@~@ElAN"
                            },
                            "duration": {
                                "text": "1 min",
                                "value": 31
                            },
                            "end_location": {
                                "lat": -34.6072175,
                                "lng": -58.3703107
                            }
                        },
                        {
                            "html_instructions": "Turn <b>right</b> onto <b>Av. Rivadavia</b><div style=\"font-size:0.9em\">Destination will be on the left</div>",
                            "distance": {
                                "text": "76 m",
                                "value": 76
                            },
                            "travel_mode": "DRIVING",
                            "maneuver": "turn-right",
                            "start_location": {
                                "lat": -34.6072175,
                                "lng": -58.3703107
                            },
                            "polyline": {
                                "points": "bffrElmgcJBPBJBHDLDJJNHJFHZX"
                            },
                            "duration": {
                                "text": "1 min",
                                "value": 26
                            },
                            "end_location": {
                                "lat": -34.607626,
                                "lng": -58.37095559999999
                            }
                        }
                    ],
                    "duration": {
                        "text": "6 mins",
                        "value": 346
                    },
                    "end_location": {
                        "lat": -34.607626,
                        "lng": -58.37095559999999
                    }
                }
            ]
        }
    ],
    "status": "OK",
    "geocoded_waypoints": [
        {
            "place_id": "EjFBdi4gQ29ycmllbnRlcyAxMDMyLTEwODAsIEJ1ZW5vcyBBaXJlcywgQXJnZW50aW5h",
            "geocoder_status": "OK",
            "types": [
                "street_address"
            ]
        },
        {
            "place_id": "EixBdi4gUml2YWRhdmlhIDI1MS0yOTksIEMxMDAyIENBQkEsIEFyZ2VudGluYQ",
            "geocoder_status": "OK",
            "types": [
                "street_address"
            ]
        }
    ],
    "estimated_price": 50
}
```
**Condition** : Si el usuario tiene deudas.

**Code** : `402`

**Content example**

```json
{ 
  "error": "Negative balance.",
  "balance": -20
}
```

## Confirmacion de alternativa de viaje para ir a destino

Eleccion de caminos para llegar a destino por parte del pasajero.

**URL** : `/api/v1/routes/confirm`

**Method** : `POST`

**Body**

```json
{
        "passenger_id" : 155,
	"route" :  {
            "overview_polyline": {
                "points": "loerElticJ?y@Bo@J]s@aZ_@sPi@ePGcCpDMbCIzCGfEIb@F~@ElANF\\Zr@l@n@"
            },
            "warnings": [],
            "bounds": {
                "northeast": {
                    "lat": -34.6030004,
                    "lng": -58.37021610000001
                },
                "southwest": {
                    "lat": -34.607626,
                    "lng": -58.38167070000001
                }
            },
            "waypoint_order": [],
            "summary": "Av. Corrientes and Av. Leandro N. Alem",
            "copyrights": "Map data ©2017 Google",
            "legs": [
                {
                    "distance": {
                        "text": "1.6 km",
                        "value": 1580
                    },
                    "traffic_speed_entry": [],
                    "end_address": "Av. Rivadavia 251-299, C1002 CABA, Argentina",
                    "via_waypoint": [],
                    "start_address": "Av. Corrientes 1032-1080, Buenos Aires, Argentina",
                    "start_location": {
                        "lat": -34.6035896,
                        "lng": -58.38167070000001
                    },
                    "steps": [
                        {
                            "html_instructions": "Head <b>east</b> on <b>Av. Corrientes</b> toward <b>Av. 9 de Julio</b>",
                            "distance": {
                                "text": "1.0 km",
                                "value": 1033
                            },
                            "travel_mode": "DRIVING",
                            "start_location": {
                                "lat": -34.6035896,
                                "lng": -58.38167070000001
                            },
                            "polyline": {
                                "points": "loerElticJ?EAU@Q?K?GBg@DODMEyAKuEOuGQ{GQ_HMsGUqGSsGAy@EiA"
                            },
                            "duration": {
                                "text": "3 mins",
                                "value": 189
                            },
                            "end_location": {
                                "lat": -34.6030004,
                                "lng": -58.37043109999999
                            }
                        },
                        {
                            "html_instructions": "Turn <b>right</b> onto <b>Av. Leandro N. Alem</b>",
                            "distance": {
                                "text": "0.4 km",
                                "value": 370
                            },
                            "travel_mode": "DRIVING",
                            "maneuver": "turn-right",
                            "start_location": {
                                "lat": -34.6030004,
                                "lng": -58.37043109999999
                            },
                            "polyline": {
                                "points": "vkerEdngcJp@C~BIx@EhACdBCt@CjAAzBG"
                            },
                            "duration": {
                                "text": "2 mins",
                                "value": 100
                            },
                            "end_location": {
                                "lat": -34.6063257,
                                "lng": -58.37021610000001
                            }
                        },
                        {
                            "html_instructions": "Slight <b>right</b> to stay on <b>Av. Leandro N. Alem</b>",
                            "distance": {
                                "text": "0.1 km",
                                "value": 101
                            },
                            "travel_mode": "DRIVING",
                            "maneuver": "turn-slight-right",
                            "start_location": {
                                "lat": -34.6063257,
                                "lng": -58.37021610000001
                            },
                            "polyline": {
                                "points": "p`frEzlgcJNDR@~@ElAN"
                            },
                            "duration": {
                                "text": "1 min",
                                "value": 31
                            },
                            "end_location": {
                                "lat": -34.6072175,
                                "lng": -58.3703107
                            }
                        },
                        {
                            "html_instructions": "Turn <b>right</b> onto <b>Av. Rivadavia</b><div style=\"font-size:0.9em\">Destination will be on the left</div>",
                            "distance": {
                                "text": "76 m",
                                "value": 76
                            },
                            "travel_mode": "DRIVING",
                            "maneuver": "turn-right",
                            "start_location": {
                                "lat": -34.6072175,
                                "lng": -58.3703107
                            },
                            "polyline": {
                                "points": "bffrElmgcJBPBJBHDLDJJNHJFHZX"
                            },
                            "duration": {
                                "text": "1 min",
                                "value": 26
                            },
                            "end_location": {
                                "lat": -34.607626,
                                "lng": -58.37095559999999
                            }
                        }
                    ],
                    "duration": {
                        "text": "6 mins",
                        "value": 346
                    },
                    "end_location": {
                        "lat": -34.607626,
                        "lng": -58.37095559999999
                    }
                }
            ]
        }
}
```

**Espcificacion de campos** 

Nombre | Tipo | Requerido
---|:---:|---
route | `Object` | Si
passenger_id | `integer` | Si


**Success Response**

**Condition** : Si se puede confirmar la ruta.

**Code** : `200`

**Content example**

```json
{
        "status": "PENDING",
        "route": {},
        "_id": {
            "$oid": "5a18594bc3749f000be87772"
        },
        "passenger_id": 162,
        "driver_id": null,
        "initTimeStamp" : "",
        "finishTimeStamp" : ""
    }
```
## Rutas disponibles

Consulta de rutas disponibles por parte del conductor.

**URL** : `/api/v1/routes/availables`

**Method** : `GET`

**Success Response**

**Condition** : Si se pueden obtener las rutas.

**Code** : `200`

**Content example**

```json
[
    {
        "status": "PENDING",
        "route": {},
        "_id": {
            "$oid": "5a18594bc3749f000be87772"
        },
        "passenger_id": 162,
        "driver_id": null,
        "initTimeStamp" : "",
        "finishTimeStamp" : ""
    }
]
```

## Todas las rutas

Consulta de rutas.

**URL** : `/api/v1/routes`

**Method** : `GET`

**Success Response**

**Condition** : Si se pueden obtener las rutas.

**Code** : `200`

**Content example**

```json
[
    {
        "status": "PENDING",
        "route": {},
        "_id": {
            "$oid": "5a18594bc3749f000be87772"
        },
        "passenger_id": 162,
        "driver_id": null,
        "initTimeStamp" : "",
        "finishTimeStamp" : ""
    },
    {
        "status": "WAITING_ACCEPTANCE",
        "route": {},
        "_id": {
            "$oid": "5a18594bc3749f000be87772"
        },
        "passenger_id": 162,
        "driver_id": null,
        "initTimeStamp" : "",
        "finishTimeStamp" : ""
    }
]
```
## Solicitar ruta

Solicitar viaje por parte del conductor.

**URL** : `/api/v1/routes/request/<string:route_id>`

**Method** : `POST`

**Body**

```json
{
	"driver_id" : 160
}
```

**Espcificacion de campos** 

Nombre | Tipo | Requerido
---|:---:|---
driver_id | `integer` | Si

**Success Response**

**Condition** : Si se pudo elegir y notificar al pasajero.

**Code** : `200`

**Content example**

```json
{
        "status": "WAITING_ACCEPTANCE",
        "route": {},
        "_id": {
            "$oid": "5a18594bc3749f000be87772"
        },
        "passenger_id": 162,
        "driver_id": null,
        "initTimeStamp" : "",
        "finishTimeStamp" : ""
    }
```

## Aceptar request de viaje de un conductor

Aceptar viaje por parte del pasajero

**URL** : `/api/v1/routes/answerRequest/<string:route_id>`

**Method** : `POST`

**Body**

```json
{
	"accepted" : true
}
```

**Espcificacion de campos** 

Nombre | Tipo | Requerido
---|:---:|---
accepted | `boolean` | Si

**Success Response**

**Condition** : Si se pudo confirmar/rechazar y notificar al conductor.

**Code** : `200`

**Content example**

```json
{
    "message": "Ruta confirmada con exito, aguarde al chofer."
}
```
o

```json
{
   "message": "Ruta rechazada con exito, aguarde a que otro chofer elija esta ruta."
}
```


## Comenzar viaje

Conductor inicia el viaje una vez que recoge al pasajero.

**URL** : `/api/v1/routes/start/<string:route_id>`

**Method** : `POST`

**Success Response**

**Condition** : Si se pudo comenzar (calculo de distancias entre usuarios) y notificar al pasajero.

**Code** : `200`

**Content example**

```json
{
        "status": "IN_PROGRESS",
        "route": {},
        "_id": {
            "$oid": "5a18594bc3749f000be87772"
        },
        "passenger_id": 162,
        "driver_id": null,
        "initTimeStamp" : "time stamp que no te interesa",
        "finishTimeStamp" : ""
}
```

## Finalizar Viaje

Conductor indica que el viaje ha terminado.

**URL** : `/api/v1/routes/finish/<string:route_id>`

**Method** : `POST`
**Success Response**

**Condition** : Si se pudo elegir y notificar al pasajero.

**Code** : `200`

**Content example**

```json
{
        "status": "FINISHED",
        "route": {},
        "_id": {
            "$oid": "5a18594bc3749f000be87772"
        },
        "passenger_id": 162,
        "driver_id": null,
        "initTimeStamp" : "time stamp que no te interesa",
        "finishTimeStamp" : "time stamp que no te interesa"
}
```