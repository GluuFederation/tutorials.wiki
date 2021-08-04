```xml
<?xml version="1.0"?>
<EntityDescriptor xmlns="urn:oasis:names:tc:SAML:2.0:metadata" xmlns:ds="http://www.w3.org/2000/09/xmldsig#" entityID="passport_saml_rp" ID="passport_saml_rp">
  <SPSSODescriptor protocolSupportEnumeration="urn:oasis:names:tc:SAML:2.0:protocol">
    <KeyDescriptor use="encryption">
      <ds:KeyInfo>
        <ds:X509Data>
          <ds:X509Certificate>MIIDWTCCAkECFEn2BnVdFe6iwZU8UwbUd+/JfReFMA0GCSqGSIb3DQEBCwUAMGkx
CzAJBgNVBAYTAklOMQswCQYDVQQIDAJHSjELMAkGA1UEBwwCU1UxDTALBgNVBAoM
BGdsdXUxEjAQBgNVBAMMCWxvY2FsaG9zdDEdMBsGCSqGSIb3DQEJARYOa2lyYW5A
Z2x1dS5vcmcwHhcNMjEwMzA0MTgyMjIwWhcNMjIwMzA0MTgyMjIwWjBpMQswCQYD
VQQGEwJJTjELMAkGA1UECAwCR0oxCzAJBgNVBAcMAlNVMQ0wCwYDVQQKDARnbHV1
MRIwEAYDVQQDDAlsb2NhbGhvc3QxHTAbBgkqhkiG9w0BCQEWDmtpcmFuQGdsdXUu
b3JnMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAx2d+z6yp4gsQBRBh
4Ux/7HzV6DjFMfwCQbxw5VUyYJWyJ3sFJ61jKBYKZA//h2mVsHmP2Q1SF6Ww0Sfa
7uuEzudyCaL405oUJyusbCSuGRNPMCWX8sU0Xhm0XkXtkGCKbnRBbexUl8ieEW+t
GvBytXk502kW+qq5tRa2y/q6+owzAqZ/IHoNUJSDtyqKS+6zOyr5Hndv389Aqprj
oLcmPFMFyU9IBZ9clongyHb3gwQM1W8DewlEKJL7TI7LDHIhAHZJEUIcpuGFtAsW
zUoqfbaFWcZ+xqRBSXp37CDfAffQjpnKPdLm9RmcX4nOPWqTUhlJdL3lRwAhL87W
tJ/gRwIDAQABMA0GCSqGSIb3DQEBCwUAA4IBAQCDU0M3jV/fR00/PgxH/kMwOrC5
MopRLAbX4CmFWLRZj/hTqk3oIEz0MwvyE4Z4+GdMhTy9hajnu1hh8bXRkjjq5BYN
PH4Yg8pJrYUFibbA9V21nekjILR8QDiNBboNPlfAdbRclm5KQy/DpDxNDRVPbY49
eqwA9ILfrqy1Qp3LR146oNVcaJ2SSSM+kyT77KRiU8vXgGmYsfYtf9lAFawc7eVZ
w7VVxQ/khMbgrhSFCaB35kUGcgkjvjQsANIHV8TQPrgWKhnwZ9oy4yj6qt/LjMS8
crz/sh77342B2USUYB5Ujz3sJh0i2Wk5z/rqlp/rq8y0txXEt6QrRG/LXCAg
</ds:X509Certificate>
        </ds:X509Data>
      </ds:KeyInfo>
      <EncryptionMethod Algorithm="http://www.w3.org/2001/04/xmlenc#aes256-cbc"/>
      <EncryptionMethod Algorithm="http://www.w3.org/2001/04/xmlenc#aes128-cbc"/>
      <EncryptionMethod Algorithm="http://www.w3.org/2001/04/xmlenc#tripledes-cbc"/>
    </KeyDescriptor>
    <NameIDFormat>urn:oasis:names:tc:SAML:2.0:nameid-format:transient</NameIDFormat>
    <AssertionConsumerService index="1" isDefault="true" Binding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST" Location="http://localhost:4200/auth/saml1/redirect"/>
    <AssertionConsumerService index="1" isDefault="true" Binding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST" Location="http://localhost:4200/auth/saml2/redirect"/>
  </SPSSODescriptor>
</EntityDescriptor>
```

## Authn Request Sample

```xml
<?xml version="1.0"?>
<samlp:AuthnRequest
    AssertionConsumerServiceURL="https://gluu.mali.org/passport/auth/saml/p2saml/callback"
    Destination="https://xx.xxx.org/idp/profile/SAML2/POST/SSO" ID="_c8a703369f9363309e99"
    IssueInstant="2021-07-16T07:54:20.463Z"
    ProtocolBinding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST" Version="2.0"
    xmlns:samlp="urn:oasis:names:tc:SAML:2.0:protocol">
    <saml:Issuer xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion">
            urn:test:example
    </saml:Issuer>
    <samlp:Extensions xmlns:samlp="urn:oasis:names:tc:SAML:2.0:protocol">
      <md:RequestedAttribute xmlns:md="urn:oasis:names:tc:SAML:2.0:metadata" isRequired="true" Name="Lastname" />
      <vetuma xmlns="urn:vetuma:SAML:2.0:extensions">
        <LG>sv</LG>
      </vetuma>
    </samlp:Extensions>
    <samlp:NameIDPolicy AllowCreate="true" Format="urn:oasis:names:tc:SAML:2.0:nameid-format:transient"
        xmlns:samlp="urn:oasis:names:tc:SAML:2.0:protocol"/>
    <samlp:RequestedAuthnContext Comparison="exact" xmlns:samlp="urn:oasis:names:tc:SAML:2.0:protocol">
        <saml:AuthnContextClassRef xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion">
            urn:oasis:names:tc:SAML:2.0:ac:classes:PasswordProtectedTransport
        </saml:AuthnContextClassRef>
    </samlp:RequestedAuthnContext>
</samlp:AuthnRequest>
```

## SAML AuthnRequest schema

https://docs.oasis-open.org/security/saml/v2.0/saml-schema-protocol-2.0.xsd

https://www.samltool.com/validate_xml.php

## SAML Response Example

```xml
<?xml version="1.0" encoding="UTF-8"?>
<saml2p:Response Destination="https://gluu.mali.org/passport/auth/saml/p2saml/callback"
    ID="_5294c7413cd14d74567e442e7e491ea9" InResponseTo="_ec204df26fc13204e672"
    IssueInstant="2021-07-19T12:28:41.725Z" Version="2.0"
    xmlns:saml2p="urn:oasis:names:tc:SAML:2.0:protocol">
    <saml2:Issuer xmlns:saml2="urn:oasis:names:tc:SAML:2.0:assertion">https://xx.xxx.org/idp/shibboleth</saml2:Issuer>
    <ds:Signature xmlns:ds="http://www.w3.org/2000/09/xmldsig#">
        <ds:SignedInfo><ds:CanonicalizationMethod Algorithm="http://www.w3.org/2001/10/xml-exc-c14n#"/><ds:SignatureMethod Algorithm="http://www.w3.org/2001/04/xmldsig-more#rsa-sha256"/>
            <ds:Reference URI="#_5294c7413cd14d74567e442e7e491ea9">
                <ds:Transforms><ds:Transform Algorithm="http://www.w3.org/2000/09/xmldsig#enveloped-signature"/><ds:Transform Algorithm="http://www.w3.org/2001/10/xml-exc-c14n#"/></ds:Transforms><ds:DigestMethod Algorithm="http://www.w3.org/2001/04/xmlenc#sha256"/>
                <ds:DigestValue>nNqxNMtxgrPX+/UlvazAoQpyqUkL37DV5wzFVx79W7k=</ds:DigestValue>
            </ds:Reference>
        </ds:SignedInfo>
        <ds:SignatureValue>zmlag0+GFdR3nsMOfBN4VzscdFNE9QwFZHE8NoVhwnLkqtjjNrJGBnhi/JcS7EnpEmQZ/e8dMzDC6OcZrq+/RdrIc/Z7vUHaq34e8nWOUBwe0v4VrhnohHLyNldlnaTEpgwV6dl+rtC5yB81SRlLbXCqKceUTwm9E9YDlifTQg9GpWQnCjVfTzPLEvHQiHKpxPZc5N7xAtuc/s9oDeOAHlgdcdskCaiAPfcRXJVIsBtxZ7sE0550bs3zifYCqxkE+RCZe7+bjhk1ganTtgnoQ0uHgf7VyGsxI4MYIxLs5pUVIvXZQ3fc6rotS2NKAMd31DISCjoxPFKWVVuQUdaLmQ==</ds:SignatureValue>
        <ds:KeyInfo>
            <ds:X509Data>
                <ds:X509Certificate>MIIDUjCCAjoCCQD4Kr87gBKDNTANBgkqhkiG9w0BAQsFADBrMQswCQYDVQQGEwJ1czELMAkGA1UE
                    CAwCdXMxCzAJBgNVBAcMAnVzMQ0wCwYDVQQKDARHbHV1MRQwEgYDVQQDDAtwMi5nbHV1Lm9yZzEd
                    MBsGCSqGSIb3DQEJARYOa2lyYW5AZ2x1dS5vcmcwHhcNMjEwMzI1MTQxNDM5WhcNMjIwMzI1MTQx
                    NDM5WjBrMQswCQYDVQQGEwJ1czELMAkGA1UECAwCdXMxCzAJBgNVBAcMAnVzMQ0wCwYDVQQKDARH
                    bHV1MRQwEgYDVQQDDAtwMi5nbHV1Lm9yZzEdMBsGCSqGSIb3DQEJARYOa2lyYW5AZ2x1dS5vcmcw
                    ggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQDPfv/Q+X1arY5p9L0YwBzNrg6XL+c8N/Gl
                    Up+97FoFSQyVarwEp26zrAIAHBkBFoHQN1bcwtj2uzRIPj7JsOo7N4DXkGsPX4bieuHi2QsloKas
                    C2Djorw0Irxob2sFlk2v9dh6ExFDh3msCNdJzo7RiEN9Be12x//2A5PhqCCS7RRY4qoBGxEgixQZ
                    zI5qUKDkEhiClal4Vx2t7eGMJxPQJDS4QsBL0xrUZ3IgA57QiG69MFBTMCqMCSio2yGiYXbMBbdQ
                    jkKgTXiXZR069Cm0U09X0C9z/V8VbASjLEgpN1D9QVUDm/d+fRcCF14TcXlKZft9dczsqsXKnBgI
                    Fl6DAgMBAAEwDQYJKoZIhvcNAQELBQADggEBAH2P2GW327Rg+7JeMPS75cxmfoQaB9yodDUwer++
                    0uqfw0POB2m6FbSGTEQ+ZTpopSKzITKk6MqDZ/AcXC6iXuVt5nzBN1mM5NCXWEx0US4Qo+BwQdfL
                    /eod9oBf6pV+c/CPQEJHFzF1jyEAjtFYL458zNju/5M5vVz0T1u0C1jSMQC8cdgJuc17tn3twTCc
                    IVx+Ak49lGlOBIl39AqFwg2NnhB0eMEuZIYY+6Yoi3WCOnadsZbZanUKvNDJ0OXosI4yGA7VDTl8
                    hHsn5+8vKgF5giVI83XvNiFl+4fqEIQhc4zMYYb9L/hjuTTnQ6Ez5S6Cp92wbJ55c8VLQqsklng=</ds:X509Certificate>
            </ds:X509Data>
        </ds:KeyInfo>
    </ds:Signature>
    <saml2p:Status><saml2p:StatusCode Value="urn:oasis:names:tc:SAML:2.0:status:Success"/></saml2p:Status>
    <saml2:EncryptedAssertion xmlns:saml2="urn:oasis:names:tc:SAML:2.0:assertion">
        <xenc:EncryptedData Id="_a1e02eb56fecbaacb24876f2a4053a42"
            Type="http://www.w3.org/2001/04/xmlenc#Element" xmlns:xenc="http://www.w3.org/2001/04/xmlenc#"><xenc:EncryptionMethod Algorithm="http://www.w3.org/2001/04/xmlenc#aes256-cbc"
            xmlns:xenc="http://www.w3.org/2001/04/xmlenc#"/>
            <ds:KeyInfo xmlns:ds="http://www.w3.org/2000/09/xmldsig#">
                <xenc:EncryptedKey Id="_661a743f6773c34db180f69cc0565a01" Recipient="urn:test:example"
                    xmlns:xenc="http://www.w3.org/2001/04/xmlenc#">
                    <xenc:EncryptionMethod Algorithm="http://www.w3.org/2001/04/xmlenc#rsa-oaep-mgf1p"
                        xmlns:xenc="http://www.w3.org/2001/04/xmlenc#"><ds:DigestMethod Algorithm="http://www.w3.org/2000/09/xmldsig#sha1"
                        xmlns:ds="http://www.w3.org/2000/09/xmldsig#"/></xenc:EncryptionMethod>
                    <ds:KeyInfo>
                        <ds:X509Data>
                            <ds:X509Certificate>MIIDVTCCAj0CFAH2tmMQZLThYtc6eA4b+JWBE3c5MA0GCSqGSIb3DQEBCwUAMGcxCzAJBgNVBAYT
                                AlVTMQswCQYDVQQIDAJVczELMAkGA1UEBwwCVVMxCzAJBgNVBAoMAlVTMRIwEAYDVQQDDAlsb2Nh
                                bGhvc3QxHTAbBgkqhkiG9w0BCQEWDmtpcmFuQGdsdXUub3JnMB4XDTIxMDYyOTEzMDczNloXDTIy
                                MDYyOTEzMDczNlowZzELMAkGA1UEBhMCVVMxCzAJBgNVBAgMAlVzMQswCQYDVQQHDAJVUzELMAkG
                                A1UECgwCVVMxEjAQBgNVBAMMCWxvY2FsaG9zdDEdMBsGCSqGSIb3DQEJARYOa2lyYW5AZ2x1dS5v
                                cmcwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQDDNvDNTOdlxb0uZhE8F2svUbBn1VrV
                                qamViWtvMFCXsW5ocNk8WAVrxflr27BRM5kd7BRuokyPNzn88q20oysgFIwkS7/+6+8hPBzU5kEQ
                                M3+8yJA5wIALypB4QDvJ5w8r3VOkmmjb7JSTONXRL4lTS452e4ZtALm6I5i+zB5Ix7NysZoDosTG
                                vn2QJCuOtHwfqvZ3UFV/8VF0/BWiw2oATUE5LMbbVmJ++/HiC1RXdvCteUe7TQLTrvgOAJxwIl08
                                cflbERhIG0szindKprcwKInQqSnZ6v9/RBRz4MC94qFWoLqNiIddrh3Kl9SjA+oJobGo/Yly2M6Y
                                Iph4f/IfAgMBAAEwDQYJKoZIhvcNAQELBQADggEBAE+H2WoxA3RKv2EQbMVjcPdCYDM/N0glakSS
                                KT0FxOHugFOGlNRgKkrHbZzdoJm/+2rgFk2KyY4iRynY3x/tCuB/PbFg8w79YYfDovTgs99zMy6T
                                NABf+Zf13OjmxrjgdgHgxyhWoytfI3xZsi2VmU+hkwtwpPTdzQI9gyy++KuEaCwwBJ+uq40Pgdao
                                ffxB/aYrDgz1VLLfuXv+QYfkOJ5DBk667FnTkKYyCnhgmJDL5plwfpWVQXGFhRI2R7ckyw1uZUci
                                z4riAqe/1lg9x7EKmMqFmB8b3yeFRCGxrBj/mCfj1enjMs8jZBHtmOql4t0TBgqTcdpqALwK74Wt /nc=</ds:X509Certificate>
                        </ds:X509Data>
                    </ds:KeyInfo>
                    <xenc:CipherData xmlns:xenc="http://www.w3.org/2001/04/xmlenc#">
                        <xenc:CipherValue>JjNg/JVZ0nqjNaOXGgWWzprPGrtm2bycP03ICLFNp1zGc3r+0knRdKfWhTdb/pkpWh5FK4Kc9amY7uEy7NrRkGa7IJJ94VLV//KbvM4WKGZoz6JmEZ31z62h4Wgt2bYjF+xW0y9DN2C1eKVmJVLG5njDRUKleISRPnDHrQxAGX/oj5GLeqRxxlmdSfv44J9fKz2O5PiKV8+V7ii6Bn6ggK/nNA6JFWhKtdyKIFHKee+ihVO2E7qRmMufjZrYl0SV4FrQncjS2sQr7lQWAxtI2hjcfparKjmYKU6ohB/3fydnUj2jUF/ZnsqqzTbILJmV2yt/vfxayfIFrgEbXStyeQ==</xenc:CipherValue>
                    </xenc:CipherData>
                </xenc:EncryptedKey>
            </ds:KeyInfo>
            <xenc:CipherData xmlns:xenc="http://www.w3.org/2001/04/xmlenc#">
                <xenc:CipherValue>ltXlPotkyNQvsy1DmnU7/1JaBfEz+xCzhpDVGeD0iyV9K9ejakpMFfMnsSASywjyNE5dXwTijgCybnkaiZZERHdm7ADCBWdPBYdnWA/oyhQV87y0DoUiw6CqgufJPVGbkbjaNWljtcphEL/v6jkYFToFsWNZSjhNCCQttL5sCE60HG/6AyPzOJOd1GcRQ6yHTZKflLYrhfsSGXLAInPfXVW3k9ygDhV1fvQPe4V1mHxZZZ6ZQ+BmN92VUy8oCOAxnHwVNEWhnoeIlaV7yLa1oMnTP/r7sKvOifRs2hUsJudJ06BTtbrynxK7/wedBSbOn8PPUam265pT8BNYkQfHDA52btjQyPk2BO2nlR8Ib7kgM+IUMIVOaaVwPErBUdeggpafPRyFaydFEwK688kXsnh0FC7Ww+Hpie0MphvoUrrH5rFbPZ9cBKDq1AaXoyJuTEOzNcsGpD6aYbkgF3QfVt8WyQN2eumPk4f8Q3siP07af5VTSZHWbyC9yUC34niz0zFJf9hxnnPd9/3ej40DOXrHXulEaV7blDhwCBDF3IGdfNTcc1SvYcBoJuaSHnj1xDw16wPf+Cr+dZJeq5nk2tAkxvenAhrXK90z+AHcP7ne9m60kPawFy8dPFJIFYt/sjb3BpDXXB9vYaYNOPJv1I1gck5n/X9DlX0Lya9r+2heFny/1Qq5i6Sdp2Iee70KD/opO/3Zb5Dd8NLv03D3cdnjrEy3ojcFNP9i9bToyB+xOoVsM+tEEu3e+akrIEeRMV9innm2AglyTpMvxj7fX/1A6Bw/BQwRYF0AHGwI66u78cF/yqsF6+FLbFD9HQiT3v28HAx0tim2onlPIAvFBgYsvxCKhXkvW0S/HhxvSnum8mMseVl5201q/2TWIGACiIXu9+o5sQBeNWF4+NFbJc9n8k1TjjyFpm0wuN14VUfGrjXamIrReRWWPv3vqY2srXRTcaBl/M9GLvA887vbLbEqMs2sAEX3Y1dBvvMv2oA+tSmbjxUoyVTuRahrLvxGcVw6R/LjkS+mwP5oJPWvjw5gMnAGPYBzoZ22KRdgclfFSmUnhJUdLJZzishGbRlDkieU4iYY9NjQRoZEu4i6RV8VxPdOPBcA7ZOYC0nvU4OdIpbXCAwwTNUyOHy362v3rV4d2tKP4XYWT8Lk+CtsN8XsoM8lVm82XOr+bfG4Mv35jwmnNhYb/Lt5AyeEF73F5cRvKxlqzSIxJI7ZzY1164J45iDle3O08+Hi5weeima42GPt0JmZuinJnx13gTQWTgq1k3RThrmDiHBHskawpAeclz6iBF5+qy/cS2+PeKsZ3DfnEithAHGWzPQ6XfTA8bN/nkaMt3A7LziMf/0eSpq7S42B4xsdbrsWAjivHMj5h51dtrSY3RtUq5uapLfq+sd4q92RkLMHf0W/CVUFpH3kZZxLnYEmQL/ivCRZGocb4ZXDGEiVSQh5N/XqpSzq3cdnd5jr09QPYT8OLKxX/cBXb9yyU+XNdgszY/3tr97bQ/lm+w5+NEqGa7EJfmUfrTZbFtpLwTyVoU708TimwvVM1TNje6Q0QIaz+IyrGIRP26eBxX4mty5JocCU8IrflKimGcGTY9vlj2TNLvVrVnJtGWo27i1MxVUgF9M114A0plBepugL99+pMeL5bLb3kHfaV+DpTYpu5JskwHV3jXnTTWvbmnMhpgJzvzJ1kCYTWZgh3jquRLZY6dtK7JRcH0ypDtt7ZShmWtjwA7NZHsXDgIN+w//4B0wdyuMFgmNjR7xNU8/o1d/C1XVAPyvNvmD7xCIZrS2aoU18oad488Jk/VNf33E632KR1KWI4hthgzElxuH6hmlHv3q6PZxMPXGvbxsITDkQAsOb+cU5JEpOZoiax13GH8EEgTO0cWJ++dW6joI0idSLXg7FKl0mCv23ALxiZ6yNrOWimdRSaFijfpfwxKgstNxKOs1qUjJgAOXwydBYKOLiAE6QcjDypIQNhrGEwGTCM8QeZ75UN5Di41g+H+sEH5k6r2TWSAj+JXymiLiab7cr0dxITWBmj6Mq0iARyPt3MSlk/W7YLmICJ8bCR3VkGkZnewSppC97P9I/rRUzubdsxfbuhBGhvfsC0yl4IXWYnGbgzdQJJstUPO2Kae8FxB77hTJCwgWo3DRa0+I+4Jj97YciyEfBC0CK3/B9bfaLCz/VSCPZ9E7piE1xdblicNULS5vaOO3Z9dKwmHIpfz6v6WF8S6+pRkMek5YpcnLR8T5OZt1SOigNaN+HjwkjeEoOGnJf4HQiKXQkvYlDkTkpL1+LlD69HmWGGhQ2cKblcIlw4Kp/pfxei6pYZ9S0s9B32sT3zhw89JHACJJ1Sz24DF42P13J/ll8KpY/IqWVea7FgESrg/ZEji44s8WbPGqFzZWeKzH/LYcexCtF5lQk09eJvigTh2qKs2DSvxmxvgiASEi+ZKIRPRzhgOLicDNjQ86SfK9qQ6VkM+JUHmeRgCMh1mH9cNCyv2MC+PgEnxq/WYQE9VPnZoTXmpm2Q5i5bugxZ4hVOHnkM8b4x+3Cm9btV0W1L+hwORs4XMsQ8TrUUTYvZCiJqaZXLw3B9Xq7AbJCSglG3kOP7KJI0lB9ySXNB5wqDjMJGi44TNI78g5GMmBh20x/9bJQai0+YczMPE3b6rsrwcrZE6RJ7ebOTT0Wu2QkzpYtnc8JRCHKesw206CF3kRNQbinuH7wHygMSavNXPVF/Ee8RF9Ymuoj7o8qpe42+H8zlHvJTASbSyM/+Jr6om1uh3qyEJ6V8hib/sl3T9RWAJVF8m9/Y6xKmefG2gRj7/qNQt3hPy12lgHmafjeor/HwiJ5QNtHUVLfZSNC/+e/u5k0JKTpJi9RhoFgsBGV+vTFdLDsSC9SmCPW77ezFoRe+pyKxLhZg5IfWE8d2pKzlL8YYdrMmdtXt/vVdOmAQbHUZhxCthdJhPfQ730BA4omO0imUaNtNRgGqxPyHfObAVs7qlZ39bivCOkIqUvRUa7iRkkdIohft28Fe6fmIHwqysXmV8CEF+1z96dmmxD17iiqABsu/1UTbhejQow3EzBFbAv4aK6BmWXZiz3f59g6py6RL0dvYzmFGaETuy5kZZZZdnR3i0qbuXuKU1+tjpU/ZWtbI0ZWagfyhk9hsmVpw/5Dr85L9xYWbb+NahseQxEJ39RhDmMR/K3kG6qfgb1OgwfYidDDG51Cz/N/ICQ7Y3Cv78Xs8YDSeaUkLZrUDjeJcZfHb+REQNfkcyvvvHlxbmA5BqIRq16iNKmwIutZ1pp5XtfqAltNmg9//wl5AD/pWkj787oTzoAXzb4qsbBabwl1JT4li2JBnPmyQNugDJt4f6ZukMwLeQ3SBTFnIDyFqc2dQ3anRfB6Szl9e/WIMua9bvNmOFND1dsuTJr9pbhtasnDjcBIZv/ZhwJHPvfAjlDq/uh+P5PIHgFbphSiL+88X7gxgeOvneCzW1oHushaFcoeEiPQfpL9Q4NnzPbGQ82iTO839FbuJMKymhuzwA3LbpbeSVUCHsHxu/W4EeaL1Ox0IFsg0yHciOSFjgJT6XFtp9B1am0C3iB3mry4OO9CDG4pqC1PoQmxt6I2OiA0tdEjSpomWRR6wLYqX5AvL0XNS1FDkO4KlYUL0Yu5cOBbsnsygmAt7aWGNSDY4421q+3XXCs0nqFoJFTkLCSkhaYKY49hpH4VA/Grzdd6Kso/oPDnVkOdjkj9ChPR5E1L76PYJ1E4cxRacZ20v3DAcjpcc1mU+CYlwrzHD3axPK0Fb9VZKjpb4LI/IX8PrB04rh75bx34xGctC2f/slXuD7udRzrPU8otKvUJ/ec3jd6DDGtFYLocnZqtlg1hiAqvxc1N96kpzT9Y7XD23x0fEMnohx7cQU5A14SJoWOVa1kWg4x/Jy2QxyM1Bl7sVqZhQ/YA9d5KUSsfYRM3x86MsnS3o7ebnqVKHXxQsNB53toj0OzbMUdyypH6nvSK0Us2EYWQpLBGvF1UwzLgS3XsYF2QAc0rDPgTMEa8pkh3WiANorLIdOT/kO6ZeFtWTrN9vTizXorY2oUkGxPeqMBKvffnwAQDcPdgcWUGqVHJbZrExDEAxrPQQ6MCvAJa/gsdXrDeKwm7XULPuBBmtUPULLE5fy0lGRAFdrx+oybAD7/NwXpwVtZ30boKOnZVE+c8FhDq4c4myOE8StD8x4L0XKwJauxoFkpLI4M0Bmir5IudG+urwu0KPumlTr6grr0TqpMMTUagbnl7Cg6BsK55nBEbzLeBKzkVGCTOulQzzV7xKL4MN0U/a0eOCWuunhWObmSkoFHtmK/xyUphkEp3jaiyG2lrHiAlt1NTrHPEWhoJoiOIu0FQocmsIb3eptgb0KBomQpiXYs1w+6rB+1kbaI1nhH1VwDgFlgX2yqGI5GSfoiOjvG7QmezRU85lRHPNZ+7/4NYi2UFGUErnEqY+ohk6VvoIehLnkujQ4cE9VTUbA2Wt4YXsppSGCrAnPN30+GS0ijTMdKJ4xzRZvByTn35i6OEAZR/Zu/Os9DBlWQNvMF0hTuyrpQZtPt/Qja19XQu1WJ75Dc1Mjo0OBhU1HG9+5F2ViWzXmBIcm8ocI935/53HQ0DF5WAtPnW7V3uomgq1QMposiQ/9WoWJsBjOze/H42kJWwKZH4i0KpciwVIDQ+eBKnaep9bGp+Milqvzjzjn2tsvqJdmV6J6AYG3nfbnNNWXqXIIKDBquuX/r6WqnsVoqlr/3MZFq03XJu3XU8Is3RfDO4g9M69VoQ6G44zSGrpa2ogkSmJZlYIIXadejTTQBq73orSHH2NFYxgokaFDcx+KgBH5Z2dzmdVsp4+oUgmrePAHS7wsuW1swgfxCF4G0d+V5YGo2aa19ohxaRNmp9eeujVKq9Zvw19PrhJEUr3P5814v7Po6vclV3jcApIphvMo3u4ruYpa9YJFT/omm/jp4+8980k48Pq3UmIp5k2xS8ytd3k0I3z3YpWOxPXbLdvIvuk21xOHEGMqsUE0uRDGoqWmqjY1nh0LjzccBknAbT0oFcsxRzO7qmhNrZ+u21iX8Of0t67S3aUt8s6/6o+xrf4ayQ8v18DxIkXqk+HBON0p3HbFGeZ9df52n4aDyjhPAunKtH7P8ZHsbE6vI3G5u665EIrmMGjr4O/ucPzEWXfLwDxM2zfMiwpYUQ5czpJ6WdDJWvLnfAU77iAZFAmjx1KcFbtMBkWYtCrg4+4kXKlQ6xIWLG0/bihmKBr5AYqJBSwXbGU9p9Hz1sv5IjTKklHZSlsqIye8vqk3VU55qnKtcsJ5e9yThLjkHM+toCoyYNm7QG18rM7qOQjHtuePbRT9Py6rwNlRsCGF/5qul56QWq/DaSRPq2oqkJCmFb+w/0DA58+5L2uIO14nEjG3tiztovNznTr9n9nP6uUQ6VV7jRo9D0uslfFXlysXlz9f3LlsCISZ0nD7ZN/t/1oi5zuX3SfM/x3xcApdHJaHRyK6/pYUUhGifSZzPjZx3McoahL3l5g/jA+Uf6u1+ZOmjkNAQJSksuBvZwVaYpu5ozrPxqiGyPPGdbnjwwn5GAIANO4UN2j6XFxn5K5bfMkacGTiEYywJXHT1KNw2BzKRJWVh6P/Rt5IfHX1ZF/PR5XcPLoqRYQYrxBON0xYm11wNez88+4TkrIcj+ixqiSl6hIgz5OCs5AKcU3B4tvOPrnAleLMpn0krCWo4Vd2Phf+mfAkEP+mg0rC3H0L1AQVpKcyYZ6PKrD+WkQS0kMuuTBI63qZcmokmR+NtTp628+3nkazKak0kIQN0PxHZT2w5892gOgnu7nqlPK/F5s3GjeUS5IgfWbhBR5cyh/WNrhRP85j/Nb9zQSqQ6ZR8Khb8ZbrqtU8IZsUuoOuAK7WKltx801DcQhkc7Foa4CaVQb5E6QjZ9RurU4ml4Kg/YTsgsvmnk3D6P6+abkkZdDUMVj8gkQ02xNK+Jpe1aBXLa9zB80wbhSTWEisfVglkKy0yh3UWJFIAqZwWgXFPJ4+y558GgyH7SxIbtlVIYHRC0zJ1WyaCMT8pdRMlmIzn1rsBN8te3GylYjTSGMy/8zfl72nZ4uLwW5jGv1J/MLBxpSsSIIfENKR1gTfngnN6UGvV4Qdx5ob25kZj3iXTo4jcWl05MPPwav1Peq5ZCn9W6BjHIgmxzMbGn4q4j+/6mdta2rEx1ZcHPcLEd3NyLJhhA2kja9Fqqzh1qvQgp1X4oB8OQWDvlL3bVYjl+jHplhPsbeUiyREwinl/PAIBnmPC5dNZbs3LUV0STFiAjsmDSH8zBh9cHnmmqbLWuch374l/o5so3TXWPCDGJRy444qMV9n+twMwWYR1d3ZNsdDYXGLnpd6NNHd2B8XhdkHrJjVBtiVbrxdGxJeBMQq0IIkR34LIQaDr3L9+nTNQY1u3PdhVbL82J41i/I1wheIulgE+aseITbHF0u3riKqh75mJ2HQItPQZ3YpNFNU6Hj7Aezrb4apcFp5FcwWar4TCBmKhDr1klQbzBhwC1kpQmtb6xsbCSsgKErnVZUcbrJLu/s4AMu0p6z5Tq9pFmGvpLWhmIyu8RNKUDN4M/82onMnhJoArzZsclLlNRutMiwGtb3YlSYHfEX49zYKvvIQnDKTURnPIVgXzcG/CJZEWyQtjuvz1P1AAm3WUMLcgihUv9l6stfczQQxbrZvt/iHaACio4OhRNvLHWYay+pRdb12YbxGOlDPO5ylog7X0rohUY8uON8DbOkcU+Wks0ITSRlxi7vxD9vQ8/w5LkyMX8fbHuinbNcoE9JfNbnLn4EA8tZbs9Isj683s/+9zAkjjYv0KuiSqPNB3y0N7t0Rfq/3DvEVdhD0L7GpZAxopXsEP1IFmVpBkpR8V99gNMCmHdPIddCCn8ip7ODE7yhIUaF/iAm5Qg/uIzEgVDCHv6RPWgi9r3LoFjV3LnoS3BXikKgpdz8yOCjOVmVlbD1fxbqezgmikBtzQEUCioy2FyXBIwM93GYBCn5M4IcTgdkSi/SagU+TGeobJfGd41/1R+KvEhRxYBbUpd8kZdxOjpE4bEJsmzGQKSB6isRXJqsVUphg1nq/mgMqOwxdmH0d0x7vRRDWYyrQSIunZpkTqw3sH00QozhYDc5DU5p8+Vse045Gw41sEXumGSMOh+tGXcCKgxWgIetnpSR7NTV9CrJyGbQkniUev+EUlSH1YIAm0xjPYaEBRi2QiqBh0aDwL2CTFmASC8TDMtEggP/XMqEWct+6yWVpiKqKBmxTz5OK4p1GMPjtc/xwtA1LEC5oLJ7pt2mxVVui+29VaAr7/7lL+lLAfAZzD8UeTbmoPIRlBOFv5w+xpy8EUE+CCbV8ofa1zwwDAU/1lPe+Jc3LqqYpgP2nMYTlzjTK2Gfy+AaWVgdraho3Kc</xenc:CipherValue>
            </xenc:CipherData>
        </xenc:EncryptedData>
    </saml2:EncryptedAssertion>
</saml2p:Response>
```


## Assertion xml

```xml
<saml2:Assertion xmlns:saml2="urn:oasis:names:tc:SAML:2.0:assertion" ID="_23457b81e95aafb78b685887421516f8" IssueInstant="2021-07-20T09:36:29.141Z" Version="2.0">
   <saml2:Issuer>https://xx.xxx.org/idp/shibboleth</saml2:Issuer>
   <saml2:Subject>
      <saml2:EncryptedID>
         <xenc:EncryptedData xmlns:xenc="http://www.w3.org/2001/04/xmlenc#" Id="_2dac095d432e3ccefd4e7f0c901409e8" Type="http://www.w3.org/2001/04/xmlenc#Element">
            <xenc:EncryptionMethod xmlns:xenc="http://www.w3.org/2001/04/xmlenc#" Algorithm="http://www.w3.org/2001/04/xmlenc#aes256-cbc"/>
            <ds:KeyInfo xmlns:ds="http://www.w3.org/2000/09/xmldsig#">
               <xenc:EncryptedKey xmlns:xenc="http://www.w3.org/2001/04/xmlenc#" Id="_569593fcd75c154530bae912e71fc1eb" Recipient="urn:test:example">
                  <xenc:EncryptionMethod xmlns:xenc="http://www.w3.org/2001/04/xmlenc#" Algorithm="http://www.w3.org/2001/04/xmlenc#rsa-oaep-mgf1p">
                     <ds:DigestMethod xmlns:ds="http://www.w3.org/2000/09/xmldsig#" Algorithm="http://www.w3.org/2000/09/xmldsig#sha1"/>
                  </xenc:EncryptionMethod>
                  <ds:KeyInfo>
                     <ds:X509Data>
                        <ds:X509Certificate>MIIDVTCCAj0CFAH2tmMQZLThYtc6eA4b+JWBE3c5MA0GCSqGSIb3DQEBCwUAMGcxCzAJBgNVBAYT
                           AlVTMQswCQYDVQQIDAJVczELMAkGA1UEBwwCVVMxCzAJBgNVBAoMAlVTMRIwEAYDVQQDDAlsb2Nh
                           bGhvc3QxHTAbBgkqhkiG9w0BCQEWDmtpcmFuQGdsdXUub3JnMB4XDTIxMDYyOTEzMDczNloXDTIy
                           MDYyOTEzMDczNlowZzELMAkGA1UEBhMCVVMxCzAJBgNVBAgMAlVzMQswCQYDVQQHDAJVUzELMAkG
                           A1UECgwCVVMxEjAQBgNVBAMMCWxvY2FsaG9zdDEdMBsGCSqGSIb3DQEJARYOa2lyYW5AZ2x1dS5v
                           cmcwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQDDNvDNTOdlxb0uZhE8F2svUbBn1VrV
                           qamViWtvMFCXsW5ocNk8WAVrxflr27BRM5kd7BRuokyPNzn88q20oysgFIwkS7/+6+8hPBzU5kEQ
                           M3+8yJA5wIALypB4QDvJ5w8r3VOkmmjb7JSTONXRL4lTS452e4ZtALm6I5i+zB5Ix7NysZoDosTG
                           vn2QJCuOtHwfqvZ3UFV/8VF0/BWiw2oATUE5LMbbVmJ++/HiC1RXdvCteUe7TQLTrvgOAJxwIl08
                           cflbERhIG0szindKprcwKInQqSnZ6v9/RBRz4MC94qFWoLqNiIddrh3Kl9SjA+oJobGo/Yly2M6Y
                           Iph4f/IfAgMBAAEwDQYJKoZIhvcNAQELBQADggEBAE+H2WoxA3RKv2EQbMVjcPdCYDM/N0glakSS
                           KT0FxOHugFOGlNRgKkrHbZzdoJm/+2rgFk2KyY4iRynY3x/tCuB/PbFg8w79YYfDovTgs99zMy6T
                           NABf+Zf13OjmxrjgdgHgxyhWoytfI3xZsi2VmU+hkwtwpPTdzQI9gyy++KuEaCwwBJ+uq40Pgdao
                           ffxB/aYrDgz1VLLfuXv+QYfkOJ5DBk667FnTkKYyCnhgmJDL5plwfpWVQXGFhRI2R7ckyw1uZUci
                           z4riAqe/1lg9x7EKmMqFmB8b3yeFRCGxrBj/mCfj1enjMs8jZBHtmOql4t0TBgqTcdpqALwK74Wt
                           /nc=
                        </ds:X509Certificate>
                     </ds:X509Data>
                  </ds:KeyInfo>
                  <xenc:CipherData xmlns:xenc="http://www.w3.org/2001/04/xmlenc#">
                     <xenc:CipherValue>t98c0ekmgVHk4D4U63KK1JA/UdX6mz8cA8hpaRPQgEGg5x9+/KkFca3gizjQmG98qUtdAdx6br40REadM1frvCJtVM89u1H+4wCJsJzrtzJ02yefU/y1fcNBM91I/MUKOLWSpUeLaLwfOSuD5tkjHjmrMbsytR3hFwDJL+xtMoScRSMlmGUXZN6YBjOczcGFK0bG50pzq2XJRCxpdc/rP8XWvXVdFTeOUmoOzL1iRk4LYOi74navG9nwKJYC53Gw0vAXj2mGGwb+6/HhyATPKcNPJcp6uSRvpZQXGfRUCRRRxqSRHALz+l5OXOMxCSi+6ZKKlS6owOhSuMXP/8p3kA==</xenc:CipherValue>
                  </xenc:CipherData>
               </xenc:EncryptedKey>
            </ds:KeyInfo>
            <xenc:CipherData xmlns:xenc="http://www.w3.org/2001/04/xmlenc#">
               <xenc:CipherValue>Cw7JY/HA9KlKycYp9MxfnLO7FZqxBs/7ioY9fujB9FCLEt8qXSRTahRNBhe0/tFgi0GPrTm6wKCeMj552ugVYnzkXzh9IhT97MqztaEEhtJa9UWkmRHoNk5kyO+/rVK7TVDit5W4rNqGnOT9zuWMShxSsTc8gKm9EW4XAXOJDQcFR5NjpU703LDgdKbv4iOZe8a9Ddxzk8YOzPfT+n5X57ho9PBZPh8OroG8GjA19KlP1S5h7HZwNlcXdUwWeSZUKez/t4K10Crnu+/MOAfwcpShefEsOXHGPMiuV9okHd7o/0TBMY49pDGVTC8+1GjiQKgOiJgi7HSeEjqphp1nUICVRwrjbtBijaWY7+z/v8fIKkvW0Ec2/ARlbRWPegUObJGw/sw4i0LAhb3HOQZPn/8mAQZP4RTS3TcOitzwG7pb9iuv4IrlBiYnzjAvxdwgVvV/QOzChnJ8dzYxQansjQlGOgZVQGvk/8sr00gjffkECVZ8BckMaT33JykMCkRj</xenc:CipherValue>
            </xenc:CipherData>
         </xenc:EncryptedData>
      </saml2:EncryptedID>
      <saml2:SubjectConfirmation Method="urn:oasis:names:tc:SAML:2.0:cm:bearer">
         <saml2:SubjectConfirmationData Address="103.206.138.15" InResponseTo="_b0b25489e26d73398a4f" NotOnOrAfter="2021-07-20T09:41:29.160Z" Recipient="https://gluu.mali.org/passport/auth/saml/p2saml/callback"/>
      </saml2:SubjectConfirmation>
   </saml2:Subject>
   <saml2:Conditions NotBefore="2021-07-20T09:36:29.141Z" NotOnOrAfter="2021-07-20T09:41:29.141Z">
      <saml2:AudienceRestriction>
         <saml2:Audience>urn:test:example</saml2:Audience>
      </saml2:AudienceRestriction>
   </saml2:Conditions>
   <saml2:AuthnStatement AuthnInstant="2021-07-20T09:36:29.030Z" SessionIndex="_8ae222478ae51148c01c7b6b3b05b06b">
      <saml2:SubjectLocality Address="103.206.138.15"/>
      <saml2:AuthnContext>
         <saml2:AuthnContextClassRef>urn:oasis:names:tc:SAML:2.0:ac:classes:PasswordProtectedTransport</saml2:AuthnContextClassRef>
      </saml2:AuthnContext>
   </saml2:AuthnStatement>
   <saml2:AttributeStatement>
      <saml2:Attribute FriendlyName="mail" Name="urn:oid:0.9.2342.19200300.100.1.3" NameFormat="urn:oasis:names:tc:SAML:2.0:attrname-format:uri">
         <saml2:AttributeValue>dhoni@gluu.org</saml2:AttributeValue>
      </saml2:Attribute>
      <saml2:Attribute FriendlyName="inum" Name="urn:oid:1.3.6.1.4.1.48710.1.3.117" NameFormat="urn:oasis:names:tc:SAML:2.0:attrname-format:uri">
         <saml2:AttributeValue>0e317005-b2bb-4682-a7ab-7d86510d843c</saml2:AttributeValue>
      </saml2:Attribute>
      <saml2:Attribute FriendlyName="uid" Name="urn:oid:0.9.2342.19200300.100.1.1" NameFormat="urn:oasis:names:tc:SAML:2.0:attrname-format:uri">
         <saml2:AttributeValue>dhoni</saml2:AttributeValue>
      </saml2:Attribute>
      <saml2:Attribute FriendlyName="displayName" Name="urn:oid:2.16.840.1.113730.3.1.241" NameFormat="urn:oasis:names:tc:SAML:2.0:attrname-format:uri">
         <saml2:AttributeValue>dhoni</saml2:AttributeValue>
      </saml2:Attribute>
      <saml2:Attribute FriendlyName="givenName" Name="urn:oid:2.5.4.42" NameFormat="urn:oasis:names:tc:SAML:2.0:attrname-format:uri">
         <saml2:AttributeValue>dhoni</saml2:AttributeValue>
      </saml2:Attribute>
   </saml2:AttributeStatement>
</saml2:Assertion>
```