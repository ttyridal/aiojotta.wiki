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

#### Server messages
```
{'SUBSCRIBE': {'LAST_UUID': 'xxxxxx-xxxx-xxxx-xxxx-xxxxxxxx', 'PATH': 'ALL'}}
```

```
{'PONG': 'ok'}
```

##### Event messages
All e

```
{"EVENT":{
  "U":"<username>",
  "A":"<username>",
  "T":"PATH",
  "ST":"NEW_UPLOAD",
  "TS":<timestamp>,
  "D":{
    "FROM":"/<username>/Jotta/Archive/<folder>/<file>",
    "actorDevice":"Jotta",
    "created":"<iso-time>",
    "dfs":"<????>",
    "fileuuid":"<uuid>",
    "md5":"<md5>",
    "mimeType":"<mimetype>",
    "modified":"<iso-time>",
    "revision":"1",
    "size":"377",
    "updated":"<iso-time>",
    "uuid":"<uuid>",
    "x-id":"<someid>"},
  "uuid":"<uuid>",
  "unixnano":sssss.nnnnn},
"Length":593}
```
```
{"EVENT":{
  "U":"<username>",
  "A":"<username>",
  "T":"PATH",
  "ST":"CREATE_DIR",
  "TS":<timestamp>,
  "D":{
    "FROM":"/<username>/Jotta/Archive/<folder>/<folder>",
    "actorDevice":"WEBAPP",
    "uuid":"<uuid>",
    "x-id":"<someid>"},
  "uuid":"<uuid>",
  "unixnano":sssss.nnnnn},
"Length":324}
```
```
{"EVENT":{
  "U":"<username>",
  "A":"<username>",
  "T":"PATH",
  "ST":"CREATE_DEVICE",
  "TS":<timestamp>,
  "D":{
    "FROM":"/<username>/<device>/null",
    "uuid":"<uuid>",
    "x-id":"<someid>"},
  "uuid":"<uuid>",
  "unixnano":sssss.nnnnn},
  "Length":288}
```
```
{"EVENT":{
  "U":"",
  "A":"",
  "T":"PATH",
  "ST":"MOVE_DIR",
  "TS":,
  "D":{
    "FROM":"/<username>/Jotta/Sync/New folder",
    "TO":"/<username>/Jotta/Sync/sharedfolder",
    "actorDevice":"<devicename>",
    "uuid":"","x-id":""},
  "uuid":"",
  "unixnano":},
"Length":361}
```
```
{"EVENT":{
  "U":"",
  "A":"",
  "T":"META",
  "ST":"INIT_SHARE_FOLDER",
  "TS":,
  "D":{
    "FROM":"/<username>/Jotta/Sync/sharedfolder",
    "members":"",
    "owner":"<username>",
    "shareId":"<uuid1>",
    "uuid":"<uuid2>",
    "x-id":"<someid>"},
  "uuid":"<uuid2>",
  "unixnano":},
"Length":380}
```
```
{"EVENT":{
  "U":"<userid>",
  "A":"<other_userid>",
  "T":"META",
  "ST":"ACCEPT_SHARE_FOLDER_INVITE",
  "TS":,
  "D":{
    "FROM":"/<userid>/Jotta/Sync/sharedfolder",
    "members":"<other_userid>",
    "owner":"<userid>",
    "shareId":"<uuid1>",
    "uuid":"<uuid2>",
    "x-id":""},
  "uuid":"<uuid2>",
  "unixnano":},
"Length":393}
```
```
{"EVENT":{
  "U":"<userid>",
  "A":"<other_userid>",
  "T":"PATH",
  "ST":"NEW_UPLOAD",
  "TS":,
  "D":{
    "FROM":"/<userid>/Jotta/Sync/sharedfolder/thefile.rtf",
    "actorDevice":"Jotta",
    "created":"",
    "dfs":"",
    "fileuuid":"",
    "md5":"","mimeType":"",
    "modified":"",
    "revision":"1",
    "size":"377",
    "updated":"",
    "uuid":"<uuid>",
    "x-id":"<someid>"},
  "uuid":"<uuid>",
  "unixnano":sssss.nnnn},
"Length":586}
```
```
{'EVENT': {
  'T': 'PATH', 
  'A': '<username>', 
  'TS': <timestamp>, 
  'uuid': 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx', 
  'D': {
     'uuid': 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx', 
     'x-id': '475869093777', 
     'FROM': '/<username>/<device>/.../<item>'}, 
  'unixnano': ssss.nnnn, 
  'ST': 'RESTORE_MP', 
  'U': '<username>'}, 
'Length': 289}
```
Delete device
```
{'EVENT': {
  'T': 'PATH', 
  'A': '<username>', 
  'TS': <timestamp>, 
  'uuid': 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx', 
  'D': {
    'actorDevice': 'WEBAPP', 
    'uuid': 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx', 
    'x-id': '<someid>', 
    'FROM': '/<username>/<device>/null'}, 
  'unixnano': sssss.nnnn, 
  'ST': 'DELETE_DEVICE', 
  'U': '<username>'}, 
'Length': 310}
```
```
{'EVENT': {
  'T': 'PATH', 
  'A': '<username>', 
  'TS': <timestamp>, 
  'uuid': 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx', 
  'D': {
    'uuid': 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx', 
    'x-id': '<someid>', 
    'FROM': '/<username>/<device>/<mountpoint>'}, 
  'unixnano': ssss.nnnnn, 
  'ST': 'DELETE_MP', 
  'U': '<username>'}, 
'Length': 289}
```
```
{'EVENT': {
  'T': 'PATH', 
  'A': '<username>', 
  'TS': <timestamp>, 
  'uuid': 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx', 
  'D': {
    'actorDevice': 'WEBAPP', 
    'uuid': 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx', 
    'x-id': '<someid>', 
    'FROM': '/<username>/<device>/<mount>/.../<folder>'}, 
    'unixnano': sssss.nnnn, 
    'ST': 'DELETE_DIR', 
    'U': '<username>'}, 
'Length': 306}
```
```
{"EVENT":{
  "U":"<username>",
  "A":"<username>",
  "T":"PATH",
  "ST":"DELETE", 
  "TS":<timestamp>,
  "D":{
    "FROM":"/<username>/Jotta/Archive/<folder>/<file>",
    "actorDevice":"WEBAPP",
    "created":"<iso-time>",
    "dfs":"<?????>",
    "fileuuid":"<uuid>",
    "md5":"<md5>",
    "mimeType":"<mimetype>",
    "modified":"<iso-time>",
    "revision":"1",
    "size":"377",
    "updated":"<iso-time>",
    "uuid":"<uuid>",
    "x-id":"<someid>"},
  "uuid":"<uuid>",
  "unixnano":sssss.nnnn},
"Length":592}
```
```
{"EVENT":{
  "U":"<username>",
  "A":"<username>",
  "T":"PATH",
  "ST":"HARD_DELETE_FILE",
  "TS":<timestamp>,
  "D":{
    "FROM":"/<username>/Jotta/Archive/<folder>/<file>",
    "actorDevice":"WEBAPP",
    "uuid":"<uuid>",
    "x-id":"<someid>"},
  "uuid":"<uuid>",
  "unixnano":sssss.nnnnn},
"Length":334}
```
share url
```
{"EVENT":{
  "U":"<username>",
  "A":"<username>",
  "T":"PATH",
  "ST":"SHARE_FILE",
  "TS":<timestamp>,
  "D":{
    "FROM":"/<username>/Jotta/Archive/>folder>/<file>",
    "actorDevice":"WEBAPP",
    "uuid":"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "x-id":"<someid>"},
  "uuid":"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxxc",
  "unixnano":ssss.nnnn},"Length":328}
```
unshare url
```
{"EVENT":{
  "U":"<username>",
  "A":"<username>",
  "T":"PATH",
  "ST":"UNSHARE_FILE",
  "TS":<timestamp>,
  "D":{
    "FROM":"/<username>/Jotta/Archive/<folder>/<file>",
    "actorDevice":"WEBAPP",
    "uuid":"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxx",
    "x-id":"<someid>"},
  "uuid":"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxx",
  "unixnano":sssss.nnnn},
  "Length":330}
```