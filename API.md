API Contract

### GET /api/load-blocks
```
response-body
{
 [
  {
    "id": <long>,
    "hash": <str>,
    "parentHash": <str>,
    "data": <str>,
    "nonce": <int>,
    "workProven": <bit>,
    "complexity": <str>,
    "timeStamp": <str>,
    "zeroes": <int>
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

### POST /api/add-block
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
