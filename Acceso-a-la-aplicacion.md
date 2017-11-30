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
password | `string` | Si
first_name | `string` | No
last_name | `string` | No
country | `string` | No
email | `string` | No
birthday | `string` | No
firebase_token | `string` | No



## Success Response

**Condition** : If everything is OK and an Account didn't exist for this User.

**Code** : `201 CREATED`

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

**Condition** : If Account already exists for User.

**Code** : `303 SEE OTHER`

**Headers** : `Location: http://testserver/api/accounts/123/`

**Content** : `{}`

### Or

**Condition** : If fields are missed.

**Code** : `400 BAD REQUEST`

**Content example**

```json
{
    "name": [
        "This field is required."
    ]
}
```

# Pagos

## Registrar un pago en el sistema.

Situacion que se da al terminar un viaje, o al querer generar uno teniendo una deuda.

**URL** : `/api/v1/users/<string:user_id>/pay`

**Method** : `POST`

**Body**

```json
{
    "amount" : 10
}
```

**Espcificacion de campos** 

Nombre | Tipo | Requerido
---|:---:|---
amount | `integer` | Si

**Success Response**

**Condition** : Si google puede encontrar alternativas de rutas.

**Code** : `200`

**Content example**

```json
{
    "message": "Su pago se ha registrado con exito!"
}
```
**Condition** : Error registrando el pago.

**Code** : `500`

**Content example**

```json
{
    "error": "Su pago no se pudo registrar con exito."
}
```
**Condition** : Error registrando el pago.

**Code** : `400`

**Condition** : Parametro amount faltante en el body.

**Content example**

```json
{
    "error": "Bad Request, amount parameter needed."
}
```

**Condition** : Ningun usuario asignado al user_id proporcionado.

**Content example**

```json
{
    "error": "Bad Request, user_id invalid."
}
```

## Obtener deuda de usuario y formas de pago

Obtencion de balance de usuario y forma de saldarlo.

**URL** : `/api/v1/users/<string:user_id>/debt`

**Method** : `GET`

**Success Response**

**Condition** : Si se pueden obtener el balance.

**Code** : `200`

**Content example**

```json
{
    "paymethods": [
        {
            "paymethod": "card",
            "parameters": {
                "expiration_month": "number",
                "ccvv": "number",
                "type": "string",
                "number": "string",
                "expiration_year": "number"
            }
        },
        {
            "paymethod": "cash",
            "parameters": {
                "type": "string"
            }
        }
    ],
    "balance": -177.74647421918672
}
```