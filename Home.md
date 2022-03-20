🎉 Hey, welcome to the ware-kv wiki !!! 🎉

# Quick Start
As you know, ware-kv is based on HTTP, so you can just use your terminal tool `curl`, or other HTTP tools, to send a request. 

Here, we take `curl` as an example.

## set
We use `curl` to make a POST request. Don't forget to use `application/json` as content type.
### code
```bash
curl -X POST http://localhost:7777/str -H 'Content-Type: application/json' -d '{"k":"name","v":"ware"}'
```
### parameter explanation
- `k`: kv's **key**
- `v`: kv's **value**
- `/str`: use `string` as a data structure
### return
Luckily, you'll see:
```bash
{"code":0,"cost_time":"329.208µs","msg":"success"}
```
which means `success`. ✅

## get
If we just read the data, GET is ok.
### code
```bash
curl http://localhost:7777/name
```
### parameter explanation
`name` is the key you've just added.
### return
Luckily, you'll see:
```bash
{"code":0,"cost_time":"8.25µs","msg":"success","result":"ware"}
```
which means you get the `name` back.
