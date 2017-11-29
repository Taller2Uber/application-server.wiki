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