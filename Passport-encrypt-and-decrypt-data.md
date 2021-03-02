```
const crypto = require('crypto')
const secretKey = 'bfRsJt6kwwCzIdLijzIJGHOA'

function encrypt (obj) {
  // Encryption compatible with Gluu EncryptionService
  const pt = JSON.stringify(obj)
  const encrypt = crypto.createCipheriv('des-ede3-ecb', secretKey, '')
  let encrypted = encrypt.update(pt, 'utf8', 'base64')
  encrypted += encrypt.final('base64')
  console.log(encrypted)
  return encrypted
}

function dencrypt (encrypted) {
  // Encryption compatible with Gluu EncryptionService
  const decipher = crypto.createDecipheriv('des-ede3-ecb', secretKey, '')
  let decrypted = decipher.update(encrypted, 'base64', 'utf8')
  decrypted += decipher.final('utf8')
  console.log(decrypted)
  return decrypted
}

const obj = {
  uid: ['wXbK1-xNlHwKFPYk4cMhCdPrMur--DZ_nqm_UIiaWOw'],
  mail: ['virat@gluu.org'],
  cn: ['unicθde tεster'],
  displayName: ['unicθde tεster'],
  givenName: ['unicθde tεster'],
  sn: [],
  provider: 'oidc'
}

const encData = encrypt(obj)
const decData = dencrypt(encData)

console.log(encData, '----', '-----', decData)

```