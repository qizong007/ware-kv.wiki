Bitmap, we use it when we want to record somthing only have two status and are sensitive to memory. More information please check [this](https://en.wikipedia.org/wiki/Bitmap).

> Tips: Because this data structure is somehow complicated, I'll use `postman` as a tool for example here.

# Set
Like other types, we set by `/bitmap` in `PUT/POST`. And we don't need request body though. You can just set a bit in bitmap. And we don't need to **create** bitmap, just request is OK. The path is `/bitmap/:key/:index`.

For example, we can make a request like `http://localhost:7777/bitmap/bm/8`, it means we set the bit which is at index 8.

# Get
If we get bitmap like [this](https://github.com/qizong007/ware-kv/wiki#get), we will get a list of index, which is `1`.

# Clear
On the contrary, we clear the bit in `DELETE`. The path is also `/bitmap/:key/:index`. The difference is the request method.

# Get Length of Bitmap
We can get the bitmap's length, or size, by `/bitmap/:key/len`.

For example, we make a GET request with path `http://localhost:7777/bitmap/bm/len`.

As a return, we'll get:
```json
{
    "code": 0,
    "cost_time": "420.458µs",
    "msg": "success",
    "result": 4
}
```

# Get Bit Count (Scale)
We can get a bitmap's bit count, or we say, total, by `/bitmap/:key/between/:left/:right`. (left-close-right-open)

For example, we make a GET request with path `http://localhost:7777/bitmap/bm/between/0/64` which means count bit in `[0,64)`.

As a return, we'll get:
```json
{
    "code": 0,
    "cost_time": "205.708µs",
    "msg": "success",
    "result": 3
}
```



