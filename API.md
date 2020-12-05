API Contract

### GET api/load-blocks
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
```
response-body
{
 [
  {
     "previousHash": <str>,
     "hash": <str>,
     "data": <str>,
     "nonce": <int>,
     "timeStamp": <str>,
     "workProven": <bool>,
  },
  ... 
 ]  
}
```

### POST api/create-block
```
request-body
{
  "data": <str>
}
```
```
response-body
{
 [
  {
     "previousHash": <str>,
     "hash": <str>,
     "data": <str>,
     "nonce": <int>,
     "timeStamp": <str>,
     "workProven": <bool>,
  },
  ...
 ]    
}
```

## PUT /api/mine-block
```
request-body
{
  "hash": <str>
}
```
```
response-body
{
 [
  {
     "previousHash": <str>,
     "hash": <str>,
     "data": <str>,
     "nonce": <int>,
     "timeStamp": <int>,
     "workProven": <bool>,
  },
  ...
 ]    
}
```
