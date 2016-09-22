#Location

At the moment, the log file is stored here
```
@ra2v:/home/nhatuan/tokenizer/logs
```

There are two log files for two components: batch process and instant process. At the moment, we store everything inside those two files (crash log, request log, ...)

#Log format when receive a request
```
STATUS|IP|requestID|timestamp|length
```

* STATUS can be: 
  * SUCCESS: when the request is successfully processed
  * FAILED: only log when the request does not have correct SECRET_KEY
* IP: the client IP address
* requestID: set by client
* timestamp: when we receive request
* length: length of the request text
