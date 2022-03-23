Set, can store many types of elements, which are **different**!

> Tips: Because this data structure is somehow complicated, I'll use `postman` as a tool for example here.

# Set
Like other types, we set by `/set` in `PUT/POST`. The important thing is in request body.
```json
{
    "k": "trash",
    "v": [
        2,
        3.14,
        "ware",
        true
    ]
}
```
Just pass the `v` by `list-struct`. As you can see, the `v` can be many types:
- string
- number
- bool

But!!! Notice that `map` and `list` is not allowed!!! Because ther are **variable**, which can not keep **unique**.

# Get
The same as [Quick Start](https://github.com/qizong007/ware-kv/wiki#get).

# Get Size of Set
We can get the set's size by `/set/:key/size`. 

For example, we make a `GET` request with path `http://localhost:7777/set/trash/size`.

As a return, we'll get:
```json
{
    "code": 0,
    "cost_time": "9.625µs",
    "msg": "success",
    "result": 4
}
```

# Contains
We can check if an element is in the set by `/set/:key/contains`. 

For example, we make a `GET` request with path `http://localhost:7777/set/trash/contains`. The element should be **in the Request Body**. Like:
```json
{
    "e": "ware"
}
```

As a return, we'll get:
```json
{
    "code": 0,
    "cost_time": "471.791µs",
    "msg": "success",
    "result": true
}
```

# Add Element
We can add an element to a set by `/set/:key/add`. 

For example, we should make a `POST` request with path `http://localhost:7777/set/trash/add`. 

And we set the request body as below:
```json
{
    "e": "new_kv"
}
```

# Remove Element
We can also remove an element from a set by `/set/:key/add`. 

For example, we should make a `DELETE` request with path `http://localhost:7777/set/trash`. 

And we set the request body as below:
```json
{
    "e": "new_kv"
}
```

# Intersect Set
*ware-kv* also support some set computing ways. If we want to get the Intersect Set between 2 sets by `/set/inter/:set1/:set2`. 

For example, we should make a `GET` request with path `http://localhost:7777/set/inter/trash/trash2`. 

Then, we can get:
```json
{
    "code": 0,
    "cost_time": "17.125µs",
    "msg": "success",
    "result": [
        3.14,
        "wq"
    ]
}
```

# Union Set
We can also get the Union Set by `/set/union/:set1/:set2`.

# Diff Set
We can also get the Diff Set by `/set/diff/:set1/:set2`.


