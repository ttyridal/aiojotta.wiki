These are some "back of the envelope" notes.. to get you started

```
# connect to api.jottacloud.com/files/v1/allocate
    async with c.post(makeurl('api', '/files/v1/allocate'), 
            headers={
                'Accept': 'application/json',
                'Authorization': 'Bearer ' + t['access_token'],
                'Content-Type': 'application/json',
            },
            data=b'{"bytes":2183,\
                    "path":"/jfs/Jotta/Archive/folder/file", \
                    "md5":"d80b5c72ee089f1e43333f084a69495c", \
                    "modified":"2017-05-17T17:32:04Z",\
                    "created":"2018-01-18T12:55:40Z"}') as r:
```

The request should give back a file handle object, with a url where data can be uploaded