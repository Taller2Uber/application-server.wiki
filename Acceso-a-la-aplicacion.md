# Alta de usuarios

## Conductor

Crear una cuenta de usuario de tipo conductor

**URL** : `/api/v1/drivers`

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
{
    'ss_id': created_driver.get('id'),
                        '_ref': created_driver.get('_ref'),
                        'fb_id': fb_id,
                        'firebase_token': firebase_token,
                        'firstname': created_driver.get('firstname'),
                        'lastname': created_driver.get('lastname'),
                        'email': created_driver.get('email'),
                        'country': created_driver.get('country'),
                        'gender': created_driver.get('gender'),
                        'latitude': request.json.get('latitude'),
                        'longitude': request.json.get('longitude'),
                        'birthday': created_driver.get('birthdate'),
                        'cars': [],
                        'available': True}
}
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