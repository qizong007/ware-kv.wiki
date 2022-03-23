Counter, yes, just a counter. But it's **thread-safe**! Just use it! For example, we can use it for **inventory**.

> Tips: Because this data structure is somehow complicated, I'll use `postman` as a tool for example here.

# Set
Like other types, we set by `/counter` in `PUT/POST`. The important thing is in request body.
```json
{
    "k": "c",
    "v": 10
}
```
Just pass a integer value.

# Get
The same as [Quick Start](https://github.com/qizong007/ware-kv/wiki#get).

# Increase
It means `v++`. We invoke by `/counter/:key/incr`.

For example, we make a `POST` request with path `http://localhost:7777/counter/c/incr`. And then we will get `return`:
```json
{
    "code": 0,
    "cost_time": "1.61875ms",
    "msg": "success",
    "result": 11
}
```

# Decrease
It means `v--`. We invoke by `/counter/:key/decr`.

For example, we make a `POST` request with path `http://localhost:7777/counter/c/decr`. And then we will get `return`:
```json
{
    "code": 0,
    "cost_time": "1.61875ms",
    "msg": "success",
    "result": 10
}
```

# Increase By Delta
It means `v = v + delta`. We invoke by `/counter/:key/incrby/:delta`.

For example, we make a `POST` request with path `http://localhost:7777/counter/c/incrby/3`. And then we will get `return`:
```json
{
    "code": 0,
    "cost_time": "1.61875ms",
    "msg": "success",
    "result": 13
}
```

# Decrease By Delta
It means `v = v - delta`. We invoke by `/counter/:key/decrby/:delta`.

For example, we make a `POST` request with path `http://localhost:7777/counter/c/decrby/3`. And then we will get `return`:
```json
{
    "code": 0,
    "cost_time": "1.61875ms",
    "msg": "success",
    "result": 10
}
```