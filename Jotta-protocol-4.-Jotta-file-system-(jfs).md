Please note that the JFS case preserving, but is **NOT case sensitive**. If you
upload `aFile` and afterward uploads `AFILE`, the latter will overwrite the former.

All jfs requests are directed at `https://jfs.jottacloud.com/jfs` noted herafter as `<base>`.
Authentication is required.

jfs objects are exhanged as xml. The root element typically contains an origin marking:
`<user time="2017-03-10-T05:32:07Z" host="dn-064">` (note bug, extra dash at end of date)

Many jfs objects have a full/limited representation, typically returned in the limited
version when listed i parents. those always present will be marked with a `*` in the representation.

The first two path elements on a jotta path are treated spesially, a typical url is:
```
<base>/<username>/<device>/<mountpoint>/folder/folder...
```


## Request template
```
GET/POST https://jfs.jottacloud.com/jfs/<path>
User-Agent: Desktop_Jottacloud 3.1.61.564 Windows_8 6.2.9200 x86_64
x-jftp-version: 2.4
x-auth-token: <token.access_token>
```

## metadata element
Objects with collections of childs support pagination. They are identified by
carrying a `<metadata first="" max="" total="N">` element. By default the server
returns the complete list. This can be paginated by adding the following query
parameters to the request:
```
first=n
max=M
web=true
```

(apparently Jottacloud feels only web pages need fast response times)
