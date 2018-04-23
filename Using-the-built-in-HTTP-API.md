# lolbot API
lolbot comes with a HTTP API that can be used to create applications based on the lolbot platform.

If you're interested in playing with this, read on!

There are a few endpoints available for usage.

*All endpoints return JSON payloads.*


***


`GET /api/stats` - `Public`

This endpoint allows you to look up a few statistics of the bot itself.

Currently, it returns a payload like this:
```json
{
    "guilds": 1,
    "ready": true,
    "shards": 1
}
```

***


`GET /api/ping` - `Public`

This endpoint returns WebSockets ping to the Discord gateway.

Currently, it returns a payload like this:
```json
{
    "ws": 20
}
```

The number should be interpreted in milliseconds; e.g. `20ms`.