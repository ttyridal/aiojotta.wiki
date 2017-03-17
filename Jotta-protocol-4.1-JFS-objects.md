## User
GET `base/[username_or_email]`

return: `<user time="2017-03-10-T05:32:07Z" host="dn-064">`

#### Child elements:
<dl>
<dt>username
<dt>account-type<dd>unlimited|free
<dt>capacity<dd>byte count account limit
<dt>max-devices
<dt>max-mobile-devices
<dt>usage<dd>in bytes
<dt>write-locked<dd>true|false
<dt>read-locked<dd>true|false
<dt>locked-cause
<dt>enable-sync<dd>true|false
<dt>enable-foldershare<dd>true|false
<dt>devices<dd>Collection of limited device objects
</dl>

## Device
```
POST <base>/<username>/[device_name]
Content-Type: application/x-www-form-urlencoded
```
post data:
```
  cid: <device_id>
  type: <device_type>
```

GET `base/<username>/[device_name]`

return: `<device time="2017-01-30-T22:22:20Z" host="dn-236">`
#### Child elements:
<dl>
<dt>*name
<dt>display_name<dd>new
<dt>*type<dd>'workstation', 'imac', 'laptop', 'macbook', 'ipad', 'android', 'iphone', 'windows_phone', 'jotta'
<dt>*sid<dd>guid
<dt>*size<dd>sum of mountpoint sizes
<dt>*modified<dd>
<dt>user
<dt>mountPoints<dd>Collection of limited mountpoint objects
<dt>metadata<dd>first, max, total, num_mountpoints
</dl>

### Interpretation of a device
The `name=Jotta, type=jotta` device is special and always present. It contains Archive, Shared, Sync mountpoints reflected in the gui
Other devices are classified as _backup_, with the intent to one-way push from device

## MountPoint
```
POST <base>/<username>/<device_name>/[mount_name]
Content-Type: application/x-www-form-urlencoded
```
post data: *empty*

GET `base/<username>/<device_name>/[mount_name]`

return: `<mountPoint time="2017-01-30-T22:22:20Z" host="dn-236">`
#### Child elements:
<dl>
<dt>*name
<dt>*size
<dt>*modified
<dt>path<dd>The path leading upto this object, ie /username/device
<dt>abspath<dd>always equal to path?
<dt>device
<dt>user
<dt>folders<dd>Collection of limited folder objects (possibly not present)
<dt>files<dd>Collection of limited folder objects (possibly not present)
<dt>metadata<dd>first, max, total, num_folders (total), num_files(total)
</dl>

## Folder
```
POST <base>/<username>/<device_name>/<mount_name>/[folder_name]?mkDir=true
Content-Type: application/x-www-form-urlencoded
```
post data: *empty*

GET `base/<username>/<device_name>/<mount_name>/[folder_name]`

return: `<folder name="....">`
#### Child elements:
<dl>
<dt>path<dd>The path leading upto this object, ie /username/device
<dt>abspath<dd>always equal to path?
<dt>folders<dd>Collection of limited folder objects
<dt>files<dd>Collection of limited folder objects
<dt>metadata<dd>first, max, total, num_folders (total), num_files(total)
</dl>
                                                                           