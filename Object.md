Object, aka `dict`, aka `map`. Actually, a `map[string]object`.

> Tips: Because this data structure is somehow complicated, I'll use `postman` as a tool for example here.

# Set
Like other types, we set by `/object` in `PUT/POST`. The important thing is in request body.
```json
{
    "k": "cool_guy",
    "v": {
        "name": "qizong007",
        "age": 18,
        "is_handsome": true,
        "addresses": [
            {
                "province": "福建",
                "city": "厦门"
            },
            {
                "province": "浙江",
                "city": "杭州"
            }
        ]
    }
}
```
As you can see, the `v` can be many types:
- string
- number
- bool
- list
- object
- even some nested and complicated structure...

# Get
The same as [Quick Start](https://github.com/qizong007/ware-kv/wiki#get).

# Get Object's Field by Key
We can get the value's field by `/object/:key/:field`. 

For example, we make a `GET` request with path `http://localhost:7777/object/cool_guy/addresses`.

As a return, we'll get:
```json
{
    "code": 0,
    "cost_time": "16.834µs",
    "msg": "success",
    "result": [
        {
            "city": "厦门",
            "province": "福建"
        },
        {
            "city": "杭州",
            "province": "浙江"
        }
    ]
}
```

# Set Object's Field by Key
Of course, we can set the value's field by `/object/:key/:field` too. 

For example, we should make a `POST` request with path `http://localhost:7777/object/cool_guy/age`. 

And we set the request body as below:
```json
{
    "v": 22
}
```

