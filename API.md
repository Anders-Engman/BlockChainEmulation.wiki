API Contract

### GET /api/load-blocks
```
response-body
{
 [
  {
    "data": <str>,
    "previousHash": <str>,
    "hash": <str>,
    "nonce": <int>,
    "timeStamp": <str>,
    "workProven": <str>,
  },
  ...
 ]    
}
```

### PUT /api/update-block
```
request-body
{
  "data":<str>
  "hash":<str>
}
```

### POST /api/create-block
```
request-body
{
  "data": <str>
}
```

## PUT /api/mine-block
```
request-body
{
  "hash": <str>
}
```
