# Networking protocols

## DNS
DNS runs on UDP port 53.<br>
**Why UDP not TCP?** because DNS queries are small and fast, TCP handshake will be overhead.<br>

DNS protocol not only resolves domain name to an IP Address.<br>
It provides information related to domain name, and this information is known as DNS records.<br>
* **A Record**<br>
`A` record maps domain name to an IPv4 address.<br>
similarly we have `AAAA` record, which maps domain name to an IPv6 address.<br>
Say, for a domain, `example.com`,<br>
Its `A` record looks like,
```
example.com  A  130.210.37.105
```
A single domain name can be mapped to multiple IP addresses.<br>
```
example.com    A    192.0.2.10
example.com    A    192.0.2.20
example.com    A    192.0.2.30
```
* **MX Record (Mail Exchange)**<br>
`MX` record finds the mail server.<br>
If someone sends email on `aditya@example.com`, how does their server know which server handles email for `@example.com`<br>
That's what an `MX` (Mail Exchange) record helps answer
```
example.com   MX   10  mail.example.com.
```
* **CNAME Record**<br>
`CNAME` record helps point one domain name to another name.<br>
If we want `www.example.com` to refer to `example.com` without maintaining a separate IP address for it.<br>
`A` record points to an IPv4 address, whereas a `CNAME` points to another domain name, it doesn't hold IPv4 address.

* **SRV Record**<br>
`SRV` record tells which hostname and port to use for a particular service.<br>
```
_sip._tcp.example.com  SRV  10  5  5060  sip.example.com
```
This tells the client that the SIP service is available at sip.example.com on TCP port 5060


### DNS Resolution

![Home Network](images/dnsresolve.png)

Client send UDP packet to resolver (port 53): "What is the IP of example.com?"<br>
Resolver checks cache, if not found, it asks Root server "Which TLD server handles `.com` ?<br>
Root server returns IP address of TLD Server to Resolver<br>
Resolver then asks TLD about Authoritative name server for `example.com`<br>
TLD server returns IP address of authoritative server for `example.com`<br>
Resolver now asks IP address of `example.com` from authoritative server.

#### Caching and TTL
Resolvers cache DNS responses to avoid repeating the full resolution process.<br>
Each DNS record has a TTL.<br>
**A non-authoritative answer means the response came from a resolver's cache, not directly from the authoritative name server.**

#### DNS is unencrypted
DNS queries are sent as plaintext UDP.<br>
ISP can see every domain visit, but not content because of TLS.<br>
**DNS over TLS(DoT)** is Encrypted DNS runs on Port 853.

#### Practical DNS querying
`nslookup discord.com`<br>
returns multiple IPs<br>
 **A non-authoritative answer means the response came from a resolver's cache, not directly from the authoritative name server.**

 `dig` is more detailed than `nslookup`

## Transport Layer Security (TLS)
Without encryption, data travels as plaintext inside IP packets, anyone in the network path (routers, ISPs) can read it.<br>
TLS encrypts the communication, so data is unreadable.<br>
TLS can be applied on top of any application-layer protocol (HTTP, FTP, SMTP, etc.).

### HTTPS = HTTP over TLS
HTTPS is not end to end encryption,<br>
if there is a proxy in between(Nginx, Cloudflare, etc), then it decrypts the traffic.<br>
This is TLS Termination.

#### Digital Signature
Hash the Document<br>
Encrypt the Hash with private key -> This is Digital Signature.<br>
Anyone with public key can decrypt the signature and then verify hash matches the document's hash.

#### Certificates
A Certificate is just a container for Public key and metadata.<br>
Standard format is X.509<br>
**How a Certificate is created ?** <br>
Generate Private Key<br>
Derive Public key from private key<br>
package public key + metadata into a certificate<br>
Sign the certificate using private key.

#### Self-signed certificates
Certificate is signed using the private key whose public key is inside it.<br>
They are not trusted by Browser/OS.

#### Certificate Chain and Certificate Authority(CA)
Certificate Authority(CA) is an organization that signs certificates<br>
The certificate we generate for our websites `example.com` are signed by an Intermediate CA.<br>
That intermediate CA is signed by a Root CA.<br>
Root CA is self-signed and pre-installed in OS certificate store.

#### TLS 1.3 Communication
A `TCP` Connection is opened first.<br>
Over that `TCP` Connection TLS handshake is done, Client gets the certificate(Server's public key + metadata)<br>
Client validates the certificate chain<br>
client and server perform a key exchange(Diffie Hellmann)<br>
A symmetric key is generated at both side without sharing.<br>
The HTTP request data is encrypted using this generated symmetric key.<br>
Encrypted HTTP data is broken into `TCP` segments<br>
`TCP` segments encapsulated inside IP Packets.

NOTE: TLS 1.2 uses RSA asymmetric algorithm, which does not provide forward secrecy.<br>
That's why TLS 1.3 uses ECDH.

#### Zero RTT(0-RTT)
If the client has previously communicated with the server, a pre-shared key (`PSK`) can be cached.<br>
On reconnection, the client can skip the handshake entirely and send encrypted data in the very first message.<br>
This is called 0-RTT (Zero Round Trip Time).

