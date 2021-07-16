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
    <samlp:Extensions>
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
