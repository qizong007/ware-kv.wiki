Every kv pair in ware-kv can bind with a `expire_time`, which means remove it after several seconds.

# Usage
We take [Quick Start](https://github.com/qizong007/ware-kv/wiki#set) as an extended example. Here, we make it more **complicated**.
```bash
curl -X POST http://localhost:7777/str -H 'Content-Type: application/json' -d '{"k":"name","v":"ware","expire_time":10}'
```
It means that, this kv pair will expire after 10 seconds. 

(PUT here is also OK)

# Notice
How can I use `expire_time`?  =>  Every `set` operations!

When you create a kv pair, you can add `expire_time` in your request body. It's an **optional** field.
