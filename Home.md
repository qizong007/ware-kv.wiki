🎉 Hey, welcome to the ware-kv wiki !!! 🎉

# Quick Start
As you know, ware-kv is based on HTTP, so you can just use your terminal tool `curl`, or other HTTP tools, to send a request. 

Here, we take `curl` as an example.

## Set
We use `curl` to make a `POST` request. Don't forget to use `application/json` as content type. 
```bash
curl -X POST http://localhost:7777/str -H 'Content-Type: application/json' -d '{"k":"name","v":"ware"}'
```
> `PUT` here is also ok.

And then, luckily, you'll see:
```json
{
    "code": 0,
    "cost_time": "329.208µs",
    "msg": "success"
}
```

## Get
If we just read the data, `GET` is ok.
```bash
curl http://localhost:7777/name
```
Then you'll get:
```json
{
    "code": 0,
    "cost_time": "8.25µs",
    "msg": "success",
    "result": "ware"
}
```
Not only `string`, we read All Types of data by `/:key`.

## Delete
If we want to delete the kv we've just created, we should 
```bash
curl -X DELETE http://localhost:7777/name
```
Then you'll get:
```json
{
    "code": 0,
    "cost_time": "50.333µs",
    "msg": "success"
}
```
After we delete the `name`, we can just try to `GET` again:
```bash
curl http://localhost:7777/name
```
For sure, we'll get:
```json
{
    "code": 20000,
    "cost_time": "72.209µs",
    "msg": "key is not existed!"
}
```
without doubt for removing it away.

Not only `string`, we delete All Types of data by `/:key`.

# More Usage
## Basic *Wares*
- [String](https://github.com/qizong007/ware-kv/wiki/String)
- [List](https://github.com/qizong007/ware-kv/wiki/List)
- [ZList](https://github.com/qizong007/ware-kv/wiki/ZList)
- [Object](https://github.com/qizong007/ware-kv/wiki/Object)
- [Set](https://github.com/qizong007/ware-kv/wiki/Set)
- [Bitmap](https://github.com/qizong007/ware-kv/wiki/Bitmap)

## Special *Wares*
- [Counter](https://github.com/qizong007/ware-kv/wiki/Counter)
- [Bloom Filter](https://github.com/qizong007/ware-kv/wiki/Bloom-Filter)
- [Distributed Lock](https://github.com/qizong007/ware-kv/wiki/Distributed-Lock)
- ~~Message Queue~~

## Others

- [Expiration](https://github.com/qizong007/ware-kv/wiki/Expiration)
- Tracker (Logic Log, like `WAL`)
- Camera (Physics Log, like `SnapShot`)
- Subscribe
- ~~Support *cache eviction*, just change the based `KVTable`.~~
- ~~Support *double-write consistency* plan for MySQL.~~ 

