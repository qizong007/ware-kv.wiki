🎉 Hey, welcome to the ware-kv wiki !!! 🎉

# Quick Start
As you know, ware-kv is based on HTTP, so you can just use your terminal tool `curl`, or other HTTP tools, to send a request. 

Here, we take `curl` as an example.

## set
We use `curl` to make a POST request. Don't forget to use `application/json` as content type.
```bash
curl -X POST http://localhost:7777/str -H 'Content-Type: application/json' -d '{"k":"name","v":"ware"}'
```
And then, luckily, you'll see:
```bash
{"code":0,"cost_time":"329.208µs","msg":"success"}
```

## get
If we just read the data, GET is ok.
```bash
curl http://localhost:7777/name
```
Then you'll get:
```bash
{"code":0,"cost_time":"8.25µs","msg":"success","result":"ware"}
```

# More Usage
(TODO!!!)
