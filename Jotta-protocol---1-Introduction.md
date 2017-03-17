## Disclaimer
This is a reverse engineering effort. I have no relation to the Jottacloud company,
except as a regular customer. This is the result of observing the official clients
with well known techniques such as network redirection, packet inspection and, to
some degree, decompiling code.

This is by no means an authorative description of the Jottacloud service. It merely
is a description of how it seemed to work at the time of writing.

## Remarks

I'm sorry, but imho, it's a mess.  The jotta protocol seems like development without
any clear ideas or a plan. "Get this feature done" kind of style.  To be fair, it
might also be that they're in a transition face, gradually improving what they have.

For us that means: a multitude of servers proposing different services, not always
with a clear separation (and often, server B will happily answer requests (official)
clients always direct to server A etc).
It is a delightful soup of json, xml and html.

## Notation
http will be indicated as follow
```
METHOD url
header1: value1
..
```

For http post request, post data is indicated as a javascript object. Format
according to Content-Type before transmitting.

