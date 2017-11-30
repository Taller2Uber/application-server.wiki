# Alta de usuarios

## Conductor

Crear una cuenta de usuario de tipo conductor

**URL** : `/api/v1/drivers`

**Method** : `POST`

**Body**

```json
{
    "fb_token": "string",
    "user_name": "string",
    "password": "string",
    "firebase_token": "string"

}
```

**Espcificacion de campos** 

Nombre | Tipo | Requerido
---|:---:|---
fb_token | `string` | Si
user_name | `string` | Si
password | `string` | Si`
firebase_token | `string` | Si
first_name | `string` | No
last_name | `string` | No
country | `string` | No
email | `string` | No
birthday | `string` | No



## Success Response

**Condition** : Datos correctos y ningun usuario con esos datos.

**Code** : `201`

**Content example**

```json
[
    {
        "available": true,
        "gender": "string",
        "_id": {
            "$oid": "string"
        },
        "firstname": "string",
        "lastname": "default",
        "firebase_token": "string",
        "fb_id": "string",
        "longitude": "string",
        "birthday": "1970-09-09T00:00:00.000Z",
        "cars": [],
        "latitude": "string",
        "_ref": "string",
        "country": "string",
        "email": "string",
        "ss_id": 164
    }
]
```

## Error Responses

**Condition** : Si ya existe el usuario.

**Code** : `400`

**Content example**

```json
{
    "error": "Driver already registered"
}
```

**Condition** : Error inesperado en la comunicacion con el shared server.

**Code** : `500`

**Content example**

```json
{
    "error": "Error communicating with Shared-Server"
}
```
## Pasajero

Crear una cuenta de usuario de tipo pasajero.

**URL** : `/api/v1/passengers`

**Method** : `POST`

**Body**

```json
{
    "fb_token": "string",
    "user_name": "string",
    "password": "string",
    "firebase_token": "string"

}
```

**Espcificacion de campos** 

Nombre | Tipo | Requerido
---|:---:|---
fb_token | `string` | Si
user_name | `string` | Si
password | `string` | Si`
firebase_token | `string` | Si
first_name | `string` | No
last_name | `string` | No
country | `string` | No
email | `string` | No
birthday | `string` | No



## Success Response

**Condition** : Datos correctos y ningun usuario con esos datos.

**Code** : `201`

**Content example**

```json
[
    {
        "gender": "string",
        "_id": {
            "$oid": "string"
        },
        "firstname": "string",
        "lastname": "default",
        "firebase_token": "string",
        "fb_id": "string",
        "longitude": "string",
        "birthday": "1970-09-09T00:00:00.000Z",
        "latitude": "string",
        "_ref": "string",
        "country": "string",
        "email": "string",
        "ss_id": 164
    }
]
```

## Error Responses

**Condition** : Si ya existe el usuario.

**Code** : `400`

**Content example**

```json
{
    "error": "Passenger already registered"
}
```

**Condition** : Error inesperado en la comunicacion con el shared server.

**Code** : `500`

**Content example**

```json
{
    "error": "Error communicating with Shared-Server"
}
```

## Login

Logueo de usuarios a la app.

**URL** : `/api/v1/users/login`

**Method** : `POST`

**Body**

```json
{
    "fb_token": "string"
}
```

**Espcificacion de campos** 

Nombre | Tipo | Requerido
---|:---:|---
fb_token | `string` | Si

o

```json
{
    "user_name": "string",
    "password": "string"
}
```

**Espcificacion de campos** 

Nombre | Tipo | Requerido
---|:---:|---
user_name | `string` | Si
password | `string` | Si

## Success Response

**Condition** : Datos correctos.

**Code** : `200`

**Content example**

```json
[
    {
        "gender": "string",
        "_id": {
            "$oid": "string"
        },
        "firstname": "string",
        "lastname": "default",
        "firebase_token": "string",
        "fb_id": "string",
        "longitude": "string",
        "birthday": "1970-09-09T00:00:00.000Z",
        "latitude": "string",
        "_ref": "string",
        "country": "string",
        "email": "string",
        "ss_id": 164,
        "type" : "passenger"
    }
]
```

## Error Responses

**Condition** : Si no se respeta ninguno de los dos bodies posibles.

**Code** : `400`

**Content example**

```json
{
    "error": "Bad Request"
}
```

**Condition** : Error inesperado en la comunicacion con el shared server.

**Code** : `500`

**Content example**

```json
{
    "error": "Error communicating with Shared-Server"
}
```
