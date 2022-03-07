# Introduction 
# Roles of the certificate
- Device Identification
- SSL Connection Provider ( proxy, vip,ztna)
- SSL Connection 
- Deep Scan: cert resign and replace 
- SSL VPN 
- ike res-sig
- North bound interface 
- user cert authentication 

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


## User Defined Cert


## CA Certificate
### NGFW_CA_SSL

### Imported CA Certs 
You can also import CA certs to 
For instance, for user auth purpose, we need to have certs signed to users and 
## Trusted (CA) Store
Need to maintain as 
## Certificate Life Cycle Management
## @todo
1. is the private key of the factory certs stored in IC? 

