There are simple steps. You just need to update your provider settings in `Passport > Providers > Your_provider`. You need to update configurations mostly all parameters with `openid-client` config

- Set `openid-client` in all 3 fields i.e. `Type`, `Mapping` and `Passport.js Strategy`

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


More docs: https://github.com/GluuFederation/docs-gluu-server-prod/pull/61/commits/dcd6f83040ed9181ff4b4ccd6303b3d4c2d7fc90