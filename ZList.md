ZList, what does it mean? Like redis's ZSet, it means `sorted-list`.

> Tips: Because this data structure is somehow complicated, I'll use `postman` as a tool for example here.

# Set
Like other types, we set by `/zlist` in `PUT/POST`. The important thing is in request body.
```json
{
    "k": "scores",
    "v": [
        {
            "val": "Chinese",
            "score": 90
        },
        {
            "val": "Math",
            "score": 130
        },
        {
            "val": "English",
            "score": 145
        }
    ]
}
```
We can pass the `v` by `list-struct`. The list's element should be like:
```json
{
    "val": {},
    "score": 1,
}
```
The `score` is the evidence for sorting, which is a float number. ZList sorts from small to large. If you want sort from large to small, just set it negative.

As you can see, the `val` can be many types:
- string
- number
- bool
- list
- object
- even some nested and complicated structure...

# Get
The same as [Quick Start](https://github.com/qizong007/ware-kv/wiki#get).

# Get Length of ZList
Look at the [List](https://github.com/qizong007/ware-kv/wiki/List#get-length-of-list). Don't forget to change `list` to `zlist`.

# Get Element of ZList By Position
Look at the [List](https://github.com/qizong007/ware-kv/wiki/List#get-element-of-list-by-position). Don't forget to change `list` to `zlist`.

As a return, we'll get:
```json
{
    "code": 0,
    "cost_time": "30.167µs",
    "msg": "success",
    "result": {
        "score": 145,
        "val": "English"
    }
}
```

# Get SubList By Scale

## Get List Start At
Look at the [List](https://github.com/qizong007/ware-kv/wiki/List#get-list-start-at). Don't forget to change `list` to `zlist`.
 
## Get List End With
Look at the [List](https://github.com/qizong007/ware-kv/wiki/List#get-list-end-with). Don't forget to change `list` to `zlist`.

## Get List Between
Look at the [List](https://github.com/qizong007/ware-kv/wiki/List#get-element-of-list-by-position). Don't forget to change `list` to `zlist`.

## Get List Between Scores
We can get a SubList whose elements' scores between `min` and `max`(includes `min` and `max`) by `/zlist/:key/in/:min/:max`.

For example, if we make a `GET` request `http://localhost:7777/zlist/scores/in/10.1/120.3`

We can get:
```json
{
    "code": 0,
    "cost_time": "15.292µs",
    "msg": "success",
    "result": [
        {
            "val": "Chinese",
            "score": 90
        },
        {
            "val": "Math",
            "score": 130
        }
    ]
}
```

# Add
For sure, we can also add elements into zlist by `/zlist/:key/add`. And they will be inserted to the list in a sorted way.

For example, we should make a `POST` request with path `http://localhost:7777/zlist/scores/add`. 

And we set the request body as below:
```json
{
    "e": {
        "val": "PE",
        "score": 90
    }
}
```
We can also add a `list`, not only one element:
```json
{
    "elements": [
        {
            "val": "Science",
            "score": 100
        },
        {
            "val": "Philosophia",
            "score": 85
        }
    ]
}
```

# Remove Element
We can also remove an element from a set by `/zlist/:key`. The evidence is the `score`.

For example, we should make a `DELETE` request with path `http://localhost:7777/zlist/scores`. 

We remove elements by `score` as below:
```json
{
    "score": 90
}
```
We can also remove by a list of `score`:
```json
{
    "scores": [85, 90, 100]
}
```
And we can also remove by a scale, just pass the `min` and `max`:
```json
{
    "min": 80,
    "max": 120
}
```
