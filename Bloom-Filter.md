Bloom Filter, a type of filter. We use it to check if an element is in the set with fewer memory cost. We usually put a filter in the front of a cache DB. More information please check [this](https://en.wikipedia.org/wiki/Bloom_filter).
> Tips: In this filter, all the data's type should be `string`.

# Set
We have two ways to set a bloom filter.
## Set Specific
Like other types, we set by `/bloom` in `PUT/POST`. We need some specific params to initialize the filter.
```json
{
    "k": "filter",
    "v": {
        "m": 1000,
        "k": 4
    }
}
```
`m` means the filter's inner bitmap's capacity, `k` means the hash times.
## Set Fuzzy
If you don't know how much should we set the `m` and `k`, don't worry! Just set by `/bloom/fool` in `PUT/POST`. We don't need specific params to initialize the filter, instead, just pass your expectation.
```json
{
    "k": "fool",
    "v": {
        "n": 10000,
        "fp": 0.1
    }
}
```
`n` means the number of elements you want to store, `fp` means the false positive rate you can stand. (You could learn false positive rate on other [wiki](https://en.wikipedia.org/wiki/Bloom_filter#Probability_of_false_positives))

# Get
Get? I don't recommend you to use this. Because it's meaningless. It's about the bitmap's value.

# Get Size of the Bloom Filter
We can get the size of the filter, or we say, the number of the elements, by `/bloom/:key/size`.

For example, we make a `GET` request with path `http://localhost:7777/bloom/filter/size`.

As a return, we'll get:
```json
{
    "code": 0,
    "cost_time": "14.458µs",
    "msg": "success",
    "result": 3
}
```

# Test
We can test if an element is in the filter by `/bloom/:key/:data`.

For example, we make a `GET` request with path `http://localhost:7777/bloom/filter/ware`.

As a return, we'll get:
```json
{
    "code": 0,
    "cost_time": "15.167µs",
    "msg": "success",
    "result": true
}
```
# Test the False Positive Rate
We can test a filter's current false positive rate by `/bloom/:key/false_rate/:n`. `n` means the number of the elements you want to store.

For example, we make a `GET` request with path `http://localhost:7777/bloom/filter/false_rate/100`.

As a return, we'll get:
```json
{
    "code": 0,
    "cost_time": "5.873334ms",
    "msg": "success",
    "result": 0.01042
}
```
# Add
We can add an element to a filter by `/bloom/:key`.

For example, we should make a `POST` request with path `http://localhost:7777/bloom/filter`.

And we set the request body as below:
```json
{
    "key": "ware"
}
```
# Clear
We can clear all the filter's elements by `/bloom/:key` in `DELETE`.



