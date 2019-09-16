## Search
Query parameter `search=<query>`, `first=0` `max=100` `asc=true`

return
```
<searchresult>
<files>
 <file>
 ..
</files>
<metadata/>
```

## Latest
`/jfs/<username>/Jotta/Latest?web=true&max=100&sort=updated`

## Download
Same as getting the file-xml, add query parameter `mode=bin` and potentially `revision=<n>` (or you'll get the latest)

http `Range` requests allowed

## Create Device
```
POST https://jfs.jottacloud.com/<user>/[device_name]
Content-Type: application/x-www-form-urlencoded
User-Agent: Desktop_Jottacloud 3.1.61.564 Windows_8 6.2.9200 x86_64
x-jftp-version: 2.4
x-auth-token: <token.access_token>
```
post data: 
```
cid: "123456789"  (value doesn't matter?)
type: "" (ref object type Device)
```

Return: device-xml

## Create Mountpoint
```
POST https://jfs.jottacloud.com/<user>/<device_name>/[mount_name]
Content-Type: application/x-www-form-urlencoded
User-Agent: Desktop_Jottacloud 3.1.61.564 Windows_8 6.2.9200 x86_64
x-jftp-version: 2.4
x-auth-token: <token.access_token>
```
post data: *empty*

Return: mountpoint-xml

## Upload file
**deprecated** see separate section about uploads. This information remains for historical reference

note different server name
```
POST https://up.jottacloud.com/<user>/<device_name>/<mount_name>/..folder../[filename]?umode=nomultipart
Content-Type: application/x-www-form-urlencoded
User-Agent: Desktop_Jottacloud 3.1.61.564 Windows_8 6.2.9200 x86_64
x-jftp-version: 2.4
JSize: <n>
x-auth-token: <token.access_token>
```
post data: bytestream

Return: file-xml

NOTE:
 * folders are created on the fly
 * JSize **must** be present and **must** match uploaded bytes
 * **file names are *not* case sensitive**

Additional possible headers
 * **JMd5**  server will validate and return corrupt file revision
 * **JCreated**  server will use *now* if not provided
 * **JModified** server will use *now* if not provided

## Move

## Delete
Mountpoint or folder:
`POST /jfs/<username>/<device>/.../[item]?dl=true

## Share, global url (no security)

## Share with specific Jotta users
