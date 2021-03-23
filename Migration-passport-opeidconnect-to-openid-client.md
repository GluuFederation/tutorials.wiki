There are simple steps. You just need to update your provider settings in `Passport > Providers > Your_provider`. You need to update configurations mostly all parameters with `openid-client` config

- Set `openid-client` in all 3 fields i.e. `Type`, `Mapping` and `Passport.js Strategy`

| passport-openidconnect | openid-client |
|------------------------|---------------|
| `clientID` | `client_id` |
| `clientSecret` | `client_secret`|
| `issuer` | `issuer` |
| `scope` | `scope` |
| No Need | `token_endpoint_auth_method: client_secret_post` |
| `authorizationURL` | No Need |
| `tokenURL` | No Need |
| `userInfoURL` | No Need | 


More docs: https://github.com/GluuFederation/docs-gluu-server-prod/pull/61/commits/dcd6f83040ed9181ff4b4ccd6303b3d4c2d7fc90


## Details for Gluu CE Upgrade script

I am not really familiar with Gluu CE upgrade script flow but as per my understanding we need to update config in ldap and the steps are given below:

The target is to update `gluuPassportConfiguration`

![gluupassportconfig](https://user-images.githubusercontent.com/39133739/112149311-d8345c00-8c04-11eb-898d-7d08ead8f258.png)

## Steps / Info

1. fetch `gluuPassportConfiguration`
1. find `providers` with `"type": "openidconnect"` data. It is Array. Like in below example: there is one data with `"type": "openidconnect"`. 
   
   Example:
   ```
   {"conf":{"serverURI":"https://gluu.mali.org","serverWebPort":8090,"postProfileEndpoint":"https://gluu.mali.org/oxauth/postlogin.htm","spTLSCert":"/etc/certs/passport-sp.crt","spTLSKey":"/etc/certs/passport-sp.key","logging":{"level":"debug","consoleLogOnly":false,"activeMQConf":{"enabled":false,"host":"","username":"","password":"","port":0}}},"idpInitiated":{"openidclient":{"authorizationEndpoint":"https://gluu.mali.org/oxauth/restv1/authorize","clientId":"1503.08e43afe-6f30-4560-934f-3b7c62d3d145","acrValues":"passport_saml"},"authorizationParams":[]},"providers":[{"id":"p2gluu","displayName":"p2gluu","type":"openidconnect","mapping":"openidconnect-default","passportStrategyId":"passport-openidconnect","enabled":true,"callbackUrl":"https://gluu.mali.org/passport/auth/p2gluu/callback","requestForEmail":false,"emailLinkingSafe":false,"options":{"userInfoURL":"https://p2.gluu.org/oxauth/restv1/userinfo","clientID":"ec9acf0a-f662-428d-b2cf-cf1676c512bc","tokenURL":"https://p2.gluu.org/oxauth/restv1/token","authorizationURL":"https://p2.gluu.org/oxauth/restv1/authorize","scope":"[\"openid\", \"email\", \"profile\"]","clientSecret":"DEmnRc2ZY9JV3KddpXDXy5wFGrHxCjI5DOrbrOob","issuer":"https://p2.gluu.org"}}]}
   ```
1. now update data
 
### Old data

```json
{
  "id": "p2gluu",
  "displayName": "p2gluu",
  "type": "openidconnect",
  "mapping": "openidconnect-default",
  "passportStrategyId": "passport-openidconnect",
  "enabled": true,
  "callbackUrl": "https://gluu.mali.org/passport/auth/p2gluu/callback",
  "requestForEmail": false,
  "emailLinkingSafe": false,
  "options": {
    "userInfoURL": "https://p2.gluu.org/oxauth/restv1/userinfo",
    "clientID": "ec9acf0a-f662-428d-b2cf-cf1676c512bc",
    "tokenURL": "https://p2.gluu.org/oxauth/restv1/token",
    "authorizationURL": "https://p2.gluu.org/oxauth/restv1/authorize",
    "scope": "[\"openid\", \"email\", \"profile\"]",
    "clientSecret": "DEmnRc2ZY9JV3KddpXDXy5wFGrHxCjI5DOrbrOob",
    "issuer": "https://p2.gluu.org"
  }
}
```

### New changes
*Update above old data with new one like below*. `Remember: Providers data is array so you may have to update multiple data`

```json
{
  "id": "p2gluu",
  "displayName": "p2gluu",
  --update_data--> "type": "openid-client",
  --update_data--> "mapping": "openid-client",
  --update_data--> "passportStrategyId": "openid-client",
  "enabled": true,
  "callbackUrl": "https://gluu.mali.org/passport/auth/p2gluu/callback",
  "requestForEmail": false,
  "emailLinkingSafe": false,
  "options": {
    --remove_key--> "userInfoURL"
    --update_key--> "client_id": "ec9acf0a-f662-428d-b2cf-cf1676c512bc",
    --remove_key--> "tokenURL"
    --remove_key--> "authorizationURL"
    "scope": "[\"openid\", \"email\", \"profile\"]",
    --update-key--> "client_secret": "DEmnRc2ZY9JV3KddpXDXy5wFGrHxCjI5DOrbrOob",
    "issuer": "https://p2.gluu.org",
    --add_key_value--> token_endpoint_auth_method: "client_secret_post"
  }
}
```