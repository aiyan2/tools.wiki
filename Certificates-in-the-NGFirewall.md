# Introduction 
PKI certificates play a very important role for traffic encryption ( ssl or ipsec) and user authentication due to its asymmetric manner. 
# Roles of the certificate

- Device Identification ( to authenticate the device before providing service) 
- SSL Connection Provider ( httpsd, proxy, vip, ztna)
- SSL Connection 
- Deep Scan: cert resign and replace 
- SSL VPN 
- ike res-sig
- North bound interface ( security fabric)
- User cert authentication 

# Local Certificate

The local certs stores locally in the device, with the private key as well.
##Factory 
As it's name indicates, the factory certificate is the unique cert for the device from the manufacture stand point, it's signed by the factory ca, ( or more accurate, factory sub-ca to well protect the root ca). Usually it takes the serial number as the subject name.
### Typical Usage
- DNS, when contacting with DNS server, it provides the local cert for ssl connection ( sys.dns)
- WebProxy, when enabling the webpoxy for https, it's acting as the ssl server certificates
- Certificate to use for https user authentication. ( sys.global)
There is also factory back cert shipped together with the device,  just in case of the factory cert can not be used (for instance, private key leak, comprised etc), the Factory back cert can take the role.

## SSL Cert
Using for vpn cert setting in order to provide all kinds of ssl services ( rsa, dsa, ecdsa, ed etc)

```
    edit "Fortinet_CA_SSL"    ---> default CA certificate to generate new server certificates for ssl inspection 
    edit "Fortinet_SSL"
    edit "Fortinet_SSL_RSA1024"
    edit "Fortinet_SSL_RSA2048"
    edit "Fortinet_SSL_RSA4096"
    edit "Fortinet_SSL_DSA1024"
    edit "Fortinet_SSL_DSA2048"
    edit "Fortinet_SSL_ECDSA256"
    edit "Fortinet_SSL_ECDSA384"
    edit "Fortinet_SSL_ECDSA521"
    edit "Fortinet_SSL_ED25519"
    edit "Fortinet_SSL_ED448"

```

## User Defined Cert
User defined cert can be imported to the system, with the cert and the private key in which ever format, one file,2 separate files, file types )

## CA Certificate
You can also import CA to the system, and use it to resign/replace the certs for ssl connection.
### NGFW_CA_SSL
For ssl inception: 
 set caname "NGFW_CA_SSL"
 set untrusted-caname "NGFW_CA_Untrusted"

### Imported CA Certs 
You can also import CA certs to 
For instance, for user auth purpose, we need to have certs signed to users and 
## Trusted (CA) Store
Need to maintain as the public ca list may change ( on example is the nearly expire of some CA recently )
## Certificate Life Cycle Management
Blow protocols provided for cert management ( request, revoke, status check, validation ) 
- ocsp 
As alternative to CRL list, ocsp is a online service usually provided by CA 
- scep 
automated method for signing up for certificates, by sign request messages
- CMP (Certificate Management Protocol) 
 
## @todo

1. is the private key of the factory certs stored in IC? 

