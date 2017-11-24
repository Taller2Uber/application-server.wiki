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