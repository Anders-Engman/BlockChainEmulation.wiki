API Contract

GET api/load-block
request-body
{
     "parent_hash": <str>
     "initial_data": <str>
     "nonce": <int>
     "timeStamp":(optional)"string"
}

POST api/create-block
request-body
{
  data:<str>
}
response
{
     "prev_hash": <str>
     "hash":<str>
     "initial_data": <str>
     "nonce": <int>
     "timeStamp":(optional)"string"
}

