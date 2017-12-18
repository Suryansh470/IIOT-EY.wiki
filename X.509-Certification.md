Maintained by : [Suryansh Agarwal](https://github.com/Suryansh470)
# X.509 Certification
X.509 is a standard that defines the format of public key certificates. X.509 certificates are used in many Internet protocols, including TLS/SSL, which is the basis for HTTPS, the secure protocol for browsing the web. They're also used in offline applications, like electronic signatures.

An X.509 certificate is a digital certificate that uses the widely accepted international X.509 public key infrastructure (PKI) standard to verify that a public key belongs to the user, computer or service identity contained within the certificate.

An X.509 certificate contains information about the identity to which a certificate is issued and the identity that issued it. Standard information in an X.509 certificate includes :
* Version – which X.509 version applies to the certificate (which indicates what data the certificate must include)
* Serial number – the identity creating the certificate must assign it a serial number that distinguishes it from other certificates
* Algorithm information – the algorithm used by the issuer to sign the certificate
* Issuer distinguished name – the name of the entity issuing the certificate (usually a certificate authority)
* Validity period of the certificate – start/end date and time
* Subject distinguished name – the name of the identity the certificate is issued to
* Subject public key information – the public key associated with the identity
* Extensions (optional)

> Further Details and links can be found here : [X.509 certification](http://searchsecurity.techtarget.com/definition/X509-certificate) 