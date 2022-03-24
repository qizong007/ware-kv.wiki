List, there's no ambiguity. A list is just a list, can store many types of elements. You can even take it as a queue, stack, dequeue, or ohter something else.

> Tips: Because this data structure is somehow complicated, I'll use `postman` as a tool for example here.

# Set
Like other types, we set by `/list` in `PUT/POST`. The important thing is in request body.
```json
{
    "k": "elements",
    "v": [
        1,
        3.14,
        "Sam",
        "Jack",
        true,
        {
            "name": "wq",
            "age": 18
        },
        [-1,0,0.9]
    ]
}
```
Just pass the `v` by `list-struct`. As you can see, the `v` can be many types:
- string
- number
- bool
- list
- object
- even some nested and complicated structure...

# Get
The same as [Quick Start](https://github.com/qizong007/ware-kv/wiki#get).

# Get Length of List
We can get the list's length by `/list/:key/len`. 

For example, we make a `GET` request with path `http://localhost:7777/list/elements/len`.

As a return, we'll get:
```json
{
    "code": 0,
    "cost_time": "35.875µs",
    "msg": "success",
    "result": 7
}
```

# Get Element of List By Position
We can get a element from the list by its position with `/list/:key/pos/:pos`. 

For example, we make a `GET` request with path `http://localhost:7777/list/elements/pos/5`.

As a return, we'll get:
```json
{
    "code": 0,
    "cost_time": "25.5µs",
    "msg": "success",
    "result": [
        -1,
        0,
        0.9
    ]
}
```

# Get SubList By Scale
We can get a part of the list by many ways, just see the words below.

## Get List Start At
We can get a SubList start at `left` as an index by `/list/:key/start/:left`.

For example, if we make a `GET` request `http://localhost:7777/list/elements/start/1`, we can get `list[1:]`.
 
## Get List End With
We can get a SubList start at `right` as an index by `/list/:key/end/:right`.

For example, if we make a `GET` request `http://localhost:7777/list/elements/end/1`, we can get `list[:2]`.

It means that, if I have a `list[1,2,3,4]`, then `list[:2]` will be like `[1,2]`. It includes the right element. It's `right-close`.

## Get List Between
We can get a SubList between `left` and `right` by `/list/:key/between/:left/:right`.

For example, if we make a `GET` request `http://localhost:7777/list/elements/between/1/3`, we can get `list[1:3]`.

And different with `/end`, it's `left-close-right-open`.

# Add
For sure, we can add elements into list by `/list/:key/add`. And it's add by `append`.

For example, we should make a `POST` request with path `http://localhost:7777/list/elements/add`. 

And we set the request body as below:
```json
{
    "e": "new_element"
}
```
We can also add a `list`, not only one element:
```json
{
    "elements": [
        {
            "name": "Eminem",
            "loves": [
                "Rap",
                {
                    "name": "海莉",
                    "relation": "父女"
                }
            ]
        },
        ["Slim", "Shady"]
    ]
}
```

# Remove
We can also remove an element from a set by `/list/:key`. 

For example, we should make a `DELETE` request with path `http://localhost:7777/list/elements`. 

We remove elements by value as below:
```json
{
    "val": {
        "age": 18,
        "name": "wq"
    }
}
```
And we can also remove by position (the `index` of the `list`) like:
```json
{
    "pos": 1
}
```
# Push
## RPush
RPush means push the element to the right side. We use it by `/list/:key/rpush`.

For example, we should make a `POST` request with path `http://localhost:7777/list/elements/rpush`. 

And we set the request body as below:
```json
{
    "e": "new_element"
}
```

## LPush
LPush means push the element to the left side. We use it by `/list/:key/lpush`.

For example, we should make a `POST` request with path `http://localhost:7777/list/elements/lpush`. 

And we set the request body as below:
```json
{
    "e": "new_element"
}
```
# Pop
## RPop
RPop means pop the right element(the last one). We use it by `/list/:key/rpop`.

For example, we should make a `DELETE` request with path `http://localhost:7777/list/elements/rpop`, with no request body, but we'll get return: 
```json
{
    "code": 0,
    "cost_time": "49.791µs",
    "msg": "success",
    "result": "new_element"
}
```

## LPop
LPop means pop the left element(the first one). We use it by `/list/:key/lpop`.

For example, we should make a `DELETE` request with path `http://localhost:7777/list/elements/lpop`, with no request body, but we'll get return: 
```json
{
    "code": 0,
    "cost_time": "49.791µs",
    "msg": "success",
    "result": "new_element"
}
```
