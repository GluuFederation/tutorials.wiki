```js

const jwt = require('jsonwebtoken')
const got = require('got')
const { v4: uuidv4 } = require('uuid')

const tokenEndpoint = "https://xxx.xxx.org/oxauth/restv1/token"
const clientId = "bf935xxxxxxxxxxxxfe58fa3e444"

// https://mkjwk.org/
const privateKey = `-----BEGIN PRIVATE KEY-----
MEECAQAwEwYHxxxxxxxxxmugPq7Q==
-----END PRIVATE KEY-----`

const defaultRpOptions = {
  algorithm: 'ES256',
  header: {
    typ: 'JWT',
    alg: 'ES256',
    kid: 'xxxxxxxxxx'
  }
}

const getRpJWT = payload => jwt.sign(payload, privateKey, defaultRpOptions)

function makeClientAssertionJWTToken (clientId, tokenEndpoint) {
  const now = new Date().getTime()
  return getRpJWT({
    iss: clientId,
    sub: clientId,
    aud: tokenEndpoint,
    jti: uuidv4(),
    exp: Math.floor(now / 1000 + 30),
    iat: now
  })
}

const token = makeClientAssertionJWTToken(clientId, tokenEndpoint)

const options = {
  responseType: 'json',
  form: {
    grant_type: 'password',
    client_assertion_type:
        'urn:ietf:params:oauth:client-assertion-type:jwt-bearer',
    client_assertion: token,
    client_id: clientId,
    username: 'admin',
    password: 'Admin@123',
    scope: 'openid profile'
  }
}

got.post(tokenEndpoint, options)
.then(response => {
  console.log(response.body)
})
.catch(error => console.log('E R R O R :', error))

```