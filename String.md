Here, we still take `curl` as a tool for example.

# Intro
String, just like what you think, what you've used in many programming language, or other database. Without doubt!!!

# Set
I think you've learned from [Quick Start](https://github.com/qizong007/ware-kv/wiki) how to `set` a string, so here, we make it more complicated.
```bash
curl -X POST http://localhost:7777/str -H 'Content-Type: application/json' -d '{"k":"name","v":"ware","expire_time":10}'
```
It means that, this kv pair will expire after 10 seconds. 
(PUT here is also OK)

# Get
There is nothing different with [Quick Start](https://github.com/qizong007/ware-kv/wiki). (Assume that you follow this wiki)
In 10 seconds, you'll get:
```json
{
    "code":0,
    "cost_time":"124.208µs",
    "msg":"success"
}
```
But after 10 seconds, you could only get:
```json
{
    "code":20000,
    "cost_time":"71.542µs",
    "msg":"key is not existed!"
}
```

# Get String's Length
We can get the value's length by `/str/:key/len`, as a return, we'll get:
```json
{
    "code":0,
    "cost_time":"5.791µs",
    "msg":"success",
    "result":4
}
```

