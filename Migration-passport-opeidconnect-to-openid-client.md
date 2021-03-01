There are simple steps. You just need to update your provider settings in `Passport > Providers > Your_provider`. You need to update configurations mostly all parameters with `openid-client` config

| passport-openidconnect | openid-client |
|------------------------|---------------|
| `clientID` | `client_id` |
| `clientSecret` | `client_secret`|
| `issuer` | `issuer` |
| `scope` | `scope` |
| No Need | `token_endpoint_auth_method` |
| `authorizationURL` | No Need |
| `tokenURL` | No Need |
| `userInfoURL` | No Need | 