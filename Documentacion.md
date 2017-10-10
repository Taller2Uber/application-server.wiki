## Alta de usuarios

### Pasajeros

    POST /api/v1/passengers

request body:
```javascript
{
	"fb_token": "EAAEL77SNHcoBAH0SydsZAtQStaTjCzQ7xqlx0XjaTzmFT8190ONKp0TtJXWVoTSLmtekrqFS3w0ln5bpqfXtiLyAyAZBftrQ5BgChytIBZB7S9C6PlLNpkYhNvGN4J11sXbiH7H9iziiv9CB7aiZBh0CgHwu8VH1egZA97LUqAtxx3Bz26HZAWe6flnrdqE93TIh1cgYZAKNC08MOROYN5aiKvRnLsS1dkw0CjZCASZCSVxV8Hf6EBacP",
	"card": {
		"number": "1231231213",
		"company": "VISA",
		"expiration_date" : "15/09"
	}
}
```
response:
````javascript
{
    "latitude": null,
    "_id": {
        "$oid": "59dcdf9a5c4a5a0f2d66885a"
    },
    "longitude": null,
    "user": {
        "gender": "female",
        "fb_id": "100184804075050",
        "fb_token": "EAAEL77SNHcoBAH0SydsZAtQStaTjCzQ7xqlx0XjaTzmFT8190ONKp0TtJXWVoTSLmtekrqFS3w0ln5bpqfXtiLyAyAZBftrQ5BgChytIBZB7S9C6PlLNpkYhNvGN4J11sXbiH7H9iziiv9CB7aiZBh0CgHwu8VH1egZA97LUqAtxx3Bz26HZAWe6flnrdqE93TIh1cgYZAKNC08MOROYN5aiKvRnLsS1dkw0CjZCASZCSVxV8Hf6EBacP",
        "name": "Nancy Albbejeiajaee Huiwitz"
    },
    "card": {
        "expiration_date": "15/09",
        "company": "VISA",
        "number": "1231231213"
    }
}
```

### Conductores

    POST /api/v1/drivers

request body:
```javascript
{
	"fb_token": "EAAEL77SNHcoBAH0SydsZAtQStaTjCzQ7xqlx0XjaTzmFT8190ONKp0TtJXWVoTSLmtekrqFS3w0ln5bpqfXtiLyAyAZBftrQ5BgChytIBZB7S9C6PlLNpkYhNvGN4J11sXbiH7H9iziiv9CB7aiZBh0CgHwu8VH1egZA97LUqAtxx3Bz26HZAWe6flnrdqE93TIh1cgYZAKNC08MOROYN5aiKvRnLsS1dkw0CjZCASZCSVxV8Hf6EBacP",
	"cars":[{"brand":"chevrolet",
		"model": "corsa",
		"license_plate":"DKU 930",
		"ac" : true,
		"year": 1980
	}]
}

```
response:
```javascript
{
    "latitude": null,
    "cars": [
        {
            "license_plate": "DKU 930",
            "brand": "chevrolet",
            "model": "corsa",
            "ac": true,
            "year": 1980
        }
    ],
    "_id": {
        "$oid": "59dcdfcd5c4a5a0f2d66885b"
    },
    "user": {
        "gender": "female",
        "fb_id": "100184804075050",
        "fb_token": "EAAEL77SNHcoBAH0SydsZAtQStaTjCzQ7xqlx0XjaTzmFT8190ONKp0TtJXWVoTSLmtekrqFS3w0ln5bpqfXtiLyAyAZBftrQ5BgChytIBZB7S9C6PlLNpkYhNvGN4J11sXbiH7H9iziiv9CB7aiZBh0CgHwu8VH1egZA97LUqAtxx3Bz26HZAWe6flnrdqE93TIh1cgYZAKNC08MOROYN5aiKvRnLsS1dkw0CjZCASZCSVxV8Hf6EBacP",
        "name": "Nancy Albbejeiajaee Huiwitz"
    },
    "longitude": null
}
```

## Login

### Para pasajeros y conductores

    POST /api/v1/users/login

Request body:

````javascript
{
	"fb_token": "EAAEL77SNHcoBAH0SydsZAtQStaTjCzQ7xqlx0XjaTzmFT8190ONKp0TtJXWVoTSLmtekrqFS3w0ln5bpqfXtiLyAyAZBftrQ5BgChytIBZB7S9C6PlLNpkYhNvGN4J11sXbiH7H9iziiv9CB7aiZBh0CgHwu8VH1egZA97LUqAtxx3Bz26HZAWe6flnrdqE93TIh1cgYZAKNC08MOROYN5aiKvRnLsS1dkw0CjZCASZCSVxV8Hf6EBacP"
}````

response:

````javascript
{
    "latitude": null,
    "card": {
        "expiration_date": "15/09",
        "company": "VISA",
        "number": "1231231213"
    },
    "_id": {
        "$oid": "59dcdf9a5c4a5a0f2d66885a"
    },
    "user": {
        "gender": "female",
        "fb_id": "100184804075050",
        "fb_token": "EAAEL77SNHcoBAH0SydsZAtQStaTjCzQ7xqlx0XjaTzmFT8190ONKp0TtJXWVoTSLmtekrqFS3w0ln5bpqfXtiLyAyAZBftrQ5BgChytIBZB7S9C6PlLNpkYhNvGN4J11sXbiH7H9iziiv9CB7aiZBh0CgHwu8VH1egZA97LUqAtxx3Bz26HZAWe6flnrdqE93TIh1cgYZAKNC08MOROYN5aiKvRnLsS1dkw0CjZCASZCSVxV8Hf6EBacP",
        "name": "Nancy Albbejeiajaee Huiwitz"
    },
    "longitude": null
}````
    

