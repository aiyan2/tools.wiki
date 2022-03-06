
### **Zero Day Attack**
Zero Day means the same day ( the day diff is 0) of the vul found ( usaully known to public and maybe patch available ) and the attack ( malware for instance) happened.
#termofcybersecurity

### **Playbook**
A sequential steps used for the purpose of implementing the security policies in an automation way. similar as the 'triggers' and store procedures in the RDBMS system. ( found in the FortiSOAR)
#termofcybersecurity

### **Smishing**
Stands for SMS Phishing, similar as email phishing while sending by SMS.
#termofcybersecurity

### 𝑯𝒐𝒑-𝒃𝒚-𝑯𝒐𝒑 vs 𝑬𝒏𝒅-𝒕𝒐_𝒆𝒏𝒅
Http defined rich set of headers, while it can be divided into 2 categories Hop-by-Hop and end to end. Hop by hop is used in the middle devices ( proxies, firewalls, gateways, ICAP servers etc). End to end is used for browser to server.
The following HTTP/1.1 headers are hop-by-hop headers:
      - Connection
      - Keep-Alive
      - Proxy-Authenticate
      - Proxy-Authorization
      - TE ( Accept-Transfer-Encoding)
      - Trailers
      - Transfer-Encoding
      - Upgrade ( to web socks)

### **OOB and IB**
Out of Band management used to connect to the device IP assigned to the management interface ( of the management VDOM), it's super powerful when network ( traffic) is down while remain the faultless availability of accessing the mgmt network for OAM purpose.

For IB (In band management), usually in a multiple tenants situation, available only for the network traffic running OK .
OOB usually has console support for lower level ( power on/off, reset, ip init, root passwd recovery etc) while IB not.
![image](https://user-images.githubusercontent.com/16219476/156940947-7f62ef9f-0273-4f0c-87d7-9d57adf77d19.png)

### 𝐀𝐋𝐏𝐍
Stands for Application-Layer Protocol Negotiation (ALPN), located in Transport Layer Security (TLS) extension, used to establish HTTP/2 connection in a more efficient way, i.e , instead of additional round trips, it can negotiate the result of upgrade to use HTTP/2 or continue with HTTP/1.1 with the existing connections.
#termofcybersecurity

### 𝐔𝐑𝐋 𝐂𝐚𝐧𝐨𝐧𝐢𝐜𝐚𝐥𝐢𝐳𝐚𝐭𝐢𝐨𝐧
Canonicalization is the way to take more than one input and output as one standard approved format ( sometime as normalization or unify). For URL Canonicalization, it refers the the process of picking the best url when there are several choices, and it usually refers to home pages. For example, www.example.com. example.com/ website example are www.example.com after url Canonicalization.
In cybersecurity, which is commonly used in webfilter. SPN in TLS certificates are also example for one certs to represent the multiple FQDN.

### EDR:  Endpoint Detection and Response
As it's name suggested, compared with network security, it focus on the endpoints ( hosts, PC, mobile devices, BYOD), to protect and detect a activities on these endpoint, and proactively prevent the spread of threats.
Similarly but not related EMR( Electronic Medical Record) which is digital version of the clinical papers.
In AWS cloud, EMR (Elastic MapReduce) refers to  a platform for processing and analyzing massive amount of data.

### 𝑺𝑶𝑨𝑹

SOAR: security product, stands for Security Orchestration Automation and Response, it's used in SoC team, with the target on operation automation, false positive reduction, productivity optimization etc.

### SecaaS 
With the growth of Saas, and in fact more like Software as a Service (SaaS) but a specific domain of cyber-security, SecaaS is a cloud based, multi-tenant model to eliminate  the suffering of security for software applications. In the nowadays, SecasS today usually includes IAM ( Identity and Access Management, MDR ( managed detection and response), DLP( Data Loss Prevention), WAF ( Web Application Security) , SIEM( Security Information and Event Management), Firewall, LDB ( Load balance),  as well as other network security ( DDoS etc)

### HMAC
HMAC stands for ( keyed) hash-based message authentication code, compared with the common hash method, it leverages a shared security KEY, for each parties in order for them to authenticate the integrity of the data received. Compare with common hash ( sha-x or md5), on HMAC, only the one who has the key can validate the integrity ( not corrupted , not modified) of the data. Therefore, some one declears that HMAC can provide the ability of verifying both the authenticity and the originator of the data.

### GRC in Cybersecurity
GRC stands for Governance, Risk, and Compliance. It's the methodology and strategy to design, implement and prove the  governance,  risk management, and compliance with regulatory and industry standards on cyber-security. It usually involves the process to design, implement and verify ( evidence) and certify/continuous-improvement on cybersecurity maturity ( Expert, Experienced,Intermediate, Beginner) #compliance #risk management
### Hairpinning

NAT hairpinning is a useful technique for accessing an internal server using a public IP. also called " traffic backhauling".
However, if the 2 or more internal servers ( Saas Apps) want to communicate each other, they have to go through the longest path ( i.e through the internet publilc IP), esp the shift of applications and data to the cloud. That should be avoid.
CISSP|PMP|CyberSecurity
5mo
for Hairpinning supported network, on how one public ips mapped to 2+ internal servers, ports fwd is a common way.....
