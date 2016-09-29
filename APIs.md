# Secret key

We will give you a secret key, don't share to third party. For example: **fe495c95d578b6**. You will set this key to the request's header named **secret_key**, or just pass it to url parameter.

# Single request

## Json

### Path
```
http://tokenize.datanee.com/json/?single=1&request_id=free_to_set&secret_key=fe495c95d578b6&content=t%C3%B4i%20y%C3%AAu%20h%C3%A0%20n%E1%BB%99i
```

**single=1** is required, **content** param is required too. **request_id** is optional.

You won't need to pass the secret key to url parameter if **secret_key** request's header was set as the provided key.

# Batch request

## Json

### Request path

Make a post request to
```
http://tokenize.datanee.com/json/?secret_key=fe495c95d578b6
```

You won't need to pass the secret key to url parameter if **secret_key** request's header was set to the provided key.

### Request body

Pass the request body as json object like example
```
{
 "request_id": "free_to_set",
 "content": "Những câu dỗ dành như \"mẹ không có tiền\", \"ở nhà con có nhiều búp bê rồi\"...đã quá \"xưa\" và càng ngày càng không có hiệu quả với trẻ. Nếu đã làm mẹ, bạn chắc chắn sẽ bị môt (hoặc thậm chí một tỷ lần) phải bối rối khó xử khi con liên tục đòi, thậm chí khóc, giãy, \"ăn vạ\"... để mẹ mua đồ chơi, bánh kẹo...\nhay một món đồ bé thích."
}
```

# Response

Response body is also json object. Segmented content is in lines as input. Each line's sentence was separated by " . " sequence.
```
{
  "request_id": "free_to_set",
  "bytes": 11576,
  "tokens": "những câu dỗ_dành như mẹ không có tiền ở nhà con có nhiều búp_bê rồi đã quá xưa và càng ngày_càng không có hiệu_quả với trẻ . nếu đã làm mẹ bạn chắc_chắn sẽ bị môt hoặc thậm chí một tỷ lần phải bối_rối khó_xử khi con liên_tục đòi thậm chí khóc giãy ăn_vạ để mẹ mua đồ_chơi bánh kẹo\nhay một món đồ bé thích"
}
```

