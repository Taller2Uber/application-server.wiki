## Obtener Conductores

Obtener todos los conductores, si se le pasa como parametro query string "available" obtenemos solo los disponibles.
 
**URL** : `/api/v1/drivers`

**Method** : `GET`

**Success Response**

**Condition** : Si se pueden obtener los conductores.

**Code** : `200`

**Content example**

```json
[
    {
        "available": true,
        "first_name": "default",
        "last_name": "default",
        "gender": null,
        "country": "default",
        "firebase_token": "df7Bfmbs_KU:APA91bGIHoBUaFEVJ-HvGav__9D0rODHFwaC-aAfho6Tkbd5Ul83PzcOhc2yQ15-        Hmtq12D9bqPBrD-WnxAZ8hxahQaz3UTYIz4DdpBNfjm61z7rrDmA6UKMNNbN3EI2O_jSZO8lZQ1q",
        "fb_id": "",
        "longitude": null,
        "state": "no_route",
        "birthday": "1970-09-09T00:00:00.000Z",
        "actual_route": null,
        "cars": [],
        "latitude": null,
        "_ref": "67515c267b6d43a412d5dae8a789054c412d1f3c",
        "_id": {
            "$oid": "5a26b8a8e69acb000be4178e"
        },
        "user_name": "pedro",
        "email": "default",
        "ss_id": 275
    }
]
```

## Obtener Conductor por Id

Obtener un conductor por su id.

**URL** : `/api/v1/drivers/<driver_id>`

**Method** : `GET`

**Success Response**

**Condition** : Si se puede obtener el conductor.

**Code** : `200`

**Content example**

```json
    {
        "available": true,
        "first_name": "default",
        "last_name": "default",
        "gender": null,
        "country": "default",
        "firebase_token": "df7Bfmbs_KU:APA91bGIHoBUaFEVJ-HvGav__9D0rODHFwaC-aAfho6Tkbd5Ul83PzcOhc2yQ15-        Hmtq12D9bqPBrD-WnxAZ8hxahQaz3UTYIz4DdpBNfjm61z7rrDmA6UKMNNbN3EI2O_jSZO8lZQ1q",
        "fb_id": "",
        "longitude": null,
        "state": "no_route",
        "birthday": "1970-09-09T00:00:00.000Z",
        "actual_route": null,
        "cars": [],
        "latitude": null,
        "_ref": "67515c267b6d43a412d5dae8a789054c412d1f3c",
        "_id": {
            "$oid": "5a26b8a8e69acb000be4178e"
        },
        "user_name": "pedro",
        "email": "default",
        "ss_id": 275
    }
```

## Actualizar conductor

Actualizar conductor por id.

**URL** : `/api/v1/drivers/<driver_id>`

**Method** : `PUT`

**Content example**

```json
    {
        "available": true,
        "first_name": "default",
        "last_name": "default",
        "gender": null,
        "country": "default",
        "firebase_token": "df7Bfmbs_KU:APA91bGIHoBUaFEVJ-HvGav__9D0rODHFwaC-aAfho6Tkbd5Ul83PzcOhc2yQ15-        Hmtq12D9bqPBrD-WnxAZ8hxahQaz3UTYIz4DdpBNfjm61z7rrDmA6UKMNNbN3EI2O_jSZO8lZQ1q",
        "fb_id": "",
        "longitude": null,
        "state": "no_route",
        "birthday": "1970-09-09T00:00:00.000Z",
        "actual_route": null,
        "cars": [],
        "latitude": null,
        "_ref": "67515c267b6d43a412d5dae8a789054c412d1f3c",
        "_id": {
            "$oid": "5a26b8a8e69acb000be4178e"
        },
        "user_name": "pedro",
        "email": "default"
    }
```

**Success Response**

**Condition** : Si se puede actualizar el conductor.

**Code** : `200`

**Content example**

```json
    {
        "available": true,
        "first_name": "default",
        "last_name": "default",
        "gender": null,
        "country": "default",
        "firebase_token": "df7Bfmbs_KU:APA91bGIHoBUaFEVJ-HvGav__9D0rODHFwaC-aAfho6Tkbd5Ul83PzcOhc2yQ15-        Hmtq12D9bqPBrD-WnxAZ8hxahQaz3UTYIz4DdpBNfjm61z7rrDmA6UKMNNbN3EI2O_jSZO8lZQ1q",
        "fb_id": "",
        "longitude": null,
        "state": "no_route",
        "birthday": "1970-09-09T00:00:00.000Z",
        "actual_route": null,
        "cars": [],
        "latitude": null,
        "_ref": "67515c267b6d43a412d5dae8a789054c412d1f3c",
        "_id": {
            "$oid": "5a26b8a8e69acb000be4178e"
        },
        "user_name": "pedro",
        "email": "default",
        "ss_id": 275
    }
```

## Obtener Pasajeros

Obtener todos los pasajeros.
 
**URL** : `/api/v1/passengers`

**Method** : `GET`

**Success Response**

**Condition** : Si se pueden obtener los pasajeros.

**Code** : `200`

**Content example**

```json
[
    {
        "first_name": "default",
        "last_name": "default",
        "gender": null,
        "firebase_token": "df7Bfmbs_KU:APA91bGIHoBUaFEVJ-HvGav__9D0rODHFwaC-aAfho6Tkbd5Ul83PzcOhc2yQ15-Hmtq12D9bqPBrD-WnxAZ8hxahQaz3UTYIz4DdpBNfjm61z7rrDmA6UKMNNbN3EI2O_jSZO8lZQ1q",
        "fb_id": "",
        "longitude": null,
        "state": "no_route",
        "birthday": "1970-09-09T00:00:00.000Z",
        "actual_route": null,
        "country": "default",
        "latitude": null,
        "_ref": "a82798b0c1fd4aff70cdfa600b0007e95607abf0",
        "_id": {
            "$oid": "5a26ba8ce69acb000be4178f"
        },
        "user_name": "passenger",
        "email": "default",
        "ss_id": 276
    }
]
```

## Obtener pasajero por Id

Obtener un pasajero por su id.

**URL** : `/api/v1/passengers/<passenger_id>`

**Method** : `GET`

**Success Response**

**Condition** : Si se puede obtener el pasajero.

**Code** : `200`

**Content example**

```json
{
    "first_name": "default",
    "last_name": "default",
    "gender": null,
    "firebase_token": "df7Bfmbs_KU:APA91bGIHoBUaFEVJ-HvGav__9D0rODHFwaC-aAfho6Tkbd5Ul83PzcOhc2yQ15-Hmtq12D9bqPBrD-WnxAZ8hxahQaz3UTYIz4DdpBNfjm61z7rrDmA6UKMNNbN3EI2O_jSZO8lZQ1q",
    "fb_id": "",
    "longitude": null,
    "state": "no_route",
    "birthday": "1970-09-09T00:00:00.000Z",
    "actual_route": null,
    "country": "default",
    "latitude": null,
    "_ref": "a82798b0c1fd4aff70cdfa600b0007e95607abf0",
    "_id": {
        "$oid": "5a26ba8ce69acb000be4178f"
    },
    "user_name": "passenger",
    "email": "default",
    "ss_id": 276
}
```

## Actualizar pasajero

Actualizar datos de pasajero.

**URL** : `/api/v1/passengers/<passenger_id>`

**Method** : `PUT`

**Content example**

```json
{
    "first_name": "default",
    "last_name": "default",
    "gender": null,
    "firebase_token": "df7Bfmbs_KU:APA91bGIHoBUaFEVJ-HvGav__9D0rODHFwaC-aAfho6Tkbd5Ul83PzcOhc2yQ15-Hmtq12D9bqPBrD-WnxAZ8hxahQaz3UTYIz4DdpBNfjm61z7rrDmA6UKMNNbN3EI2O_jSZO8lZQ1q",
    "fb_id": "",
    "longitude": null,
    "state": "no_route",
    "birthday": "1970-09-09T00:00:00.000Z",
    "actual_route": null,
    "country": "default",
    "latitude": null,
    "_ref": "a82798b0c1fd4aff70cdfa600b0007e95607abf0",
    "_id": {
        "$oid": "5a26ba8ce69acb000be4178f"
    },
    "user_name": "passenger",
    "email": "default"
}
```

**Success Response**

**Condition** : Si se puede actualizar el conductor.

**Code** : `200`

**Content example**

```json
{
    "first_name": "default",
    "last_name": "default",
    "gender": null,
    "firebase_token": "df7Bfmbs_KU:APA91bGIHoBUaFEVJ-HvGav__9D0rODHFwaC-aAfho6Tkbd5Ul83PzcOhc2yQ15-Hmtq12D9bqPBrD-WnxAZ8hxahQaz3UTYIz4DdpBNfjm61z7rrDmA6UKMNNbN3EI2O_jSZO8lZQ1q",
    "fb_id": "",
    "longitude": null,
    "state": "no_route",
    "birthday": "1970-09-09T00:00:00.000Z",
    "actual_route": null,
    "country": "default",
    "latitude": null,
    "_ref": "a82798b0c1fd4aff70cdfa600b0007e95607abf0",
    "_id": {
        "$oid": "5a26ba8ce69acb000be4178f"
    },
    "user_name": "passenger",
    "email": "default",
    "ss_id": 276
}
```