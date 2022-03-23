Distributed Lock, don't be afraid, it's just a lock. Because we use it in `distributed` environment mostly.

# Get
The same as [Quick Start](https://github.com/qizong007/ware-kv/wiki#get). We get the lock information like:
```json
{
    "code": 0,
    "cost_time": "15.625µs",
    "msg": "success",
    "result": {
        "is_locked": false,
        "time_left": 0
    }
}
```
`is_locked` means the lock's status， `time_left` means how many seconds past can we get the lock.

# Lock
We set the lock by `/lock/:key`.

For example, we lock in `POST/PUT` by `http://localhost:7777/lock/lk`. The request body is:
```json
{
    "t": 15,
    "retry_times": 10,
    "retry_interval": 1000
}
```
`t` means the auto-release time for solving the *hunger* problem. `retry_times` means the times we will cost to retry when we fail to get the lock. `retry_interval` is the interval for retry. (seconds)

Then, we will get:
```json
{
    "code": 0,
    "cost_time": "3.728292ms",
    "msg": "success",
    "result": "c8th8b86qe7ktqslhoeg"
}
```
You should record the result! It's a `GUID` for unlock the lock. It says that '*It is better for the doer to undo what he has done*'.

At this time, if we use same request to race for the lock, we will get:
```json
{
    "code": 90001,
    "cost_time": "10.001643542s",
    "msg": "lock race failed"
}
```

# Unlock
We set the lock by `/unlock/:key`.

For example, we lock in `POST` by `http://localhost:7777/unlock/lk`. The request body is:
```json
{
    "guid": "c8th8b86qe7ktqslhoeg"
}
```
If we don't unlock the lock, it will auto release after the `t` you set before.