### Code

```
const crypto = require('crypto')
const secretKey = 'bfRsJt6kwwCzIdLijzIJGHOA'

function encrypt (obj) {
  // Encryption compatible with Gluu EncryptionService
  const pt = JSON.stringify(obj)
  const encrypt = crypto.createCipheriv('des-ede3-ecb', secretKey, '')
  let encrypted = encrypt.update(pt, 'utf8', 'base64')
  encrypted += encrypt.final('base64')
  return encrypted
}

function dencrypt (encrypted) {
  // Encryption compatible with Gluu EncryptionService
  const decipher = crypto.createDecipheriv('des-ede3-ecb', secretKey, '')
  let decrypted = decipher.update(encrypted, 'base64', 'utf8')
  decrypted += decipher.final('utf8')
  return decrypted
}

const obj = {
  uid: ['wXbK1-xNlHwKFPYk4cMhCdPrMur--DZ_nqm_UIiaWOw'],
  mail: ['test@gluu.org'],
  cn: ['unicθde tεster'],
  displayName: ['unicθde tεster'],
  givenName: ['unicθde tεster'],
  sn: [],
  provider: 'oidc'
}

const encData = encrypt(obj)
const decData = dencrypt(encData)

console.log('Encrypted Data: ', encData)
console.log('----------')
console.log('Plain Data after Decryption: ', decData)

```

### Output

```
Encrypted Data:  CPjnjPBpPkJh3/n86CiB/wmvAMeF8RpWPOJlqfdKcCd5K+9cquDsYPL3DD/6k4i4rPn8AP/uUr4pW0C5GE4ajf/8A04V++wcO/t37w4LsHk+nmsZO8PHnhZmbqvV9ek+rE7tpxApEl9kmWKja6t8i+TMb74WP85TiO93kGutNZuqKvyKV0DEZvDGnc9oQwSHjbCXzaT9HBSUYrVhNHt5lOiUyuAjpJ1Fg5Q82c/oKxX80y5s6SllvckzC3DA8FXP4e1Yl6e8Tyz6YnU9lb+oYQ==
----------
Plain Data after Decryption:  {"uid":["wXbK1-xNlHwKFPYk4cMhCdPrMur--DZ_nqm_UIiaWOw"],"mail":["test@gluu.org"],"cn":["unicθde tεster"],"displayName":["unicθde tεster"],"givenName":["unicθde tεster"],"sn":[],"provider":"oidc"}
```