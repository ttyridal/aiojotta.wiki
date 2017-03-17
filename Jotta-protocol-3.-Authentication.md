Earlier authentication to Jotta servers employed http basic authentication.
This is still supported (and used by the android client). Jotta now also supports
token based authentication, which is quite nice, and can possibly open for safe
"inter-cloud" services in the future (ie. let Facebook access your jotta account
without giving them your password).

## Basic authentication
Not much to say, include `Authentication: Basic base64(username:password)` in all
requests that need it.

## Token authentication
### Register client
```
POST https://api.jottacloud.com/auth/v1/register
Content-Type: application/x-www-form-urlencoded
Authorization: Bearer c2xrZmpoYWRsZmFramhkc2xma2phaHNkbGZramhhc2xkZmtqaGFzZGxrZmpobGtq
Accept: application/json
```
post data: 
```
device_id: "123456789sssssssssssssssssss"  (value doesn't matter?)
```

Returns a `regres` json object containing `client_id` and `client_secret`

### Request token
```
POST https://api.jottacloud.com/auth/v1/token
Content-Type: application/x-www-form-urlencoded
Accept: application/json
```
post data:
```
  client_id: regres.client_id
  client_secret: regres.client_secret
  grant_type: 'PASSWORD'
  username: 'email_or_jotta_login'
  password: 'shhhh'
```

Returns a `token` json object containing `access_token`, `expires_in` (seconds)
`refresh_token` and `token_type` (bearer)

### Refresh token
```
POST https://api.jottacloud.com/auth/v1/token
Content-Type: application/x-www-form-urlencoded
Accept: application/json
```
post data:
```
  client_id: regres.client_id
  client_secret: regres.client_secret
  grant_type: 'REFRESH_TOKEN'
  refresh_token: token.refresh_token
```
Returns a new `token`

### Authenticated requests
For using the token, include a
`x-auth-token` http header with value `token.access_token`
