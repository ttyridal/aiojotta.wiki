### Get web token
```
GET api.jottacloud.com/rest/token/<username>/createToken
User-Agent: Mozilla/5.0
x-auth-token: <token.access_token>
```

Return:
```
<token>
  <username>...</username>
  <authToken>...</authToken>
</token>
```
### Subscribe to events (websockets)
url: `websocket.jottacloud.com`
`/ws/<token.username>/<token.authToken>`

Communication is json objects

After protocol upgrade, send:
```
{"SUBSCRIBE":{
  "path":"ALL",
  "UA": "Desktop_Jottacloud.3.1.61.564.Windows_8.6.2.9200.x86_64"
}}
```

At appropriate intervals send

`{'PING': 'Ok'}`
