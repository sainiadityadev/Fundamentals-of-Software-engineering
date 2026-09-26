# Nginx
Nginx is a piece of software that sits between clients and backend servers.<br>
It does two major things: <br>
Serve static content directly<br>
Act as a reverse proxy between the internet and backend.<br>

### Nginx as a web Server
#### What is a Web Server?
A web server is a program that listens for incoming HTTP requests on a network port (80 for HTTP, 443 for HTTPS) and responds with content.<br>

Static content means files that don't change like HTML files, images, CSS stylesheets, JavaScript files.<br>
Nginx reads these directly from disk and sends them back.

### Nginx as a reverse proxy
#### What is a proxy?
A **proxy** or forward proxy, sits in front of client and makes request on the behalf of client. Here server has no idea about client.<br>
A **reverse proxy** is a server that sits in front of backend servers. Clients only ever talk to the reverse proxy. The reverse proxy then decides which backend server should handle the request, forwards it, gets the response, and sends it back to the client.<br>
Reverse proxy is opposite, Here client has no idea about server, it talks to nginx.

### Use cases of Reverse proxy
#### 1. Load balancer<br>
A load balancer is a reverse proxy that also distributes traffic across multiple backend servers using a load distribution algorithm like Round Robin, IP hash.<br>
**Load balancer** = reverse proxy + smart backend selection.

#### 2. Backend routing
Nginx can inspect the URL path of incoming request and route it to completely different backend servers.<br> Like,<br>
`/app1/...` → routes to the App 1 cluster of servers<br>
`/app2/...` → routes to the App 2 cluster<br>
`/v1/...` → routes to old version backend<br>

#### 3. Request Transformation and Authentication
Nginx can modify the request before it even reaches the backend.<br> Like,<br>
Add or remove HTTP headers<br>
Authenticate the request(validate token or API key) before it reaches application code.<br>
TLS termination, forward HTTP request to backend.

#### 4. Server Health check
Nginx can actively monitor backend servers. If a backend goes down, Nginx detects this and automatically stops sending traffic to it.

#### 5. API Gateway
An API Gateway is a reverse proxy with additional features:<br>Like,<br>
Rate Limiting: Reject a client if making too many requests.<br> 
API versioning: Route `/v1` to old stable and `/v2` to new servers.<br>
**API Gateway** = reverse proxy + rate limiting + API versioning + other features.

## Nginx as Layer 4 vs Layer 7 proxying
Layer 4 and Layer 7 are the two layers at which Nginx can act as a proxy.<br>
The key question is: **how much does Nginx know about the traffic it is forwarding?**

### Nginx as Layer 4 proxy (Transport layer)
At Layer 4, Nginx only sees the TCP/IP header information(source IP and port, Destination IP and port). Nothing about the application-level content.<br>
**This information is never encrypted**. Even inside a TLS-encrypted session, the IP headers travel in plain text. Anyone with a network sniffer at ISP or router can see source/destination IPs and ports. <br> This is by design because routers need this information to forward packets.<br>

#### what Nginx can do with this layer 4 information?
Allow or block traffic based on source/destination IP or port.<br>
Redirect ports, anything going to port 5433 should actually go to port 5432<br>
Forward the raw TCP stream to a backend without touching the content.

#### when to use layer 4 proxy?
when Nginx doesn't understand the application protocol.<br>
you tell Nginx, "Don't try to understand this. Just take the raw TCP/UDP stream and forward it to the right backend."<br>
PostgreSQL, MySQL (DB protocol) — Nginx has no idea how to parse a query.<br>
WebRTC - real time communication protocol.

In Nginx configuration, Layer 4 proxying is done inside the `stream {}` context.<br>
Caching is not possible at Layer 4 proxying. 
```
stream {
    server {
        listen 5432;
        proxy_pass backend_db:5432;
    }
}
```

#### Stickiness problem with layer 4 proxy
Consequence of Layer 4 proxying: a TCP connection is locked to one backend. Once Nginx forwards that connection to Backend A, every packet in that TCP session goes to Backend A. This is connection stickiness or session affinity, and it limits load balancing flexibility.


### Nginx as Layer 7 proxy (Application layer)
At layer 7, Nginx understands the application protocol. It can read, parse, and modify the actual content of messages.<br>
Like for an HTTP request, Nginx can see:<br>
The HTTP method (GET, POST, PUT, DELETE, etc.)<br>
The URL/path being requested<br>
All HTTP headers (Authorization, Content-Type, Cookie, etc.)<br>
Request body.<br>

#### what Nginx can do with layer 7 information?
Backend routing,<br>
API Gateway,<br>
**Connection sharing**: Because HTTP is stateless, Nginx understands that each request is independent. It can reuse an existing TCP connection to serve multiple client requests. This is much more efficient than Layer 4.<br>
**Protocol translation** — Accept HTTP/2 from the client, speak HTTP/1.1 to the backend, for example.<br> 

In Nginx configuration, Layer 7 proxying is done inside the `http {}` context.
```
http {
    server {
        listen 443 ssl;
        location /api/ {
            proxy_pass http://backend_app;
        }
    }
}
```

#### The TLS Decryption Requirement
As a layer 7 proxy, to read application-level content, **Nginx must decrypt TLS/HTTPS traffic first.**<br>
Because HTTPS encrypts the HTTP payload. The IP headers are visible, but the HTTP method, URL, headers, and body are all encrypted. A Layer 7 proxy must:<br>
Terminate the TLS connection, read the application level content and forward the unencrypted request to the backend, if backend is on internal network.

This means Nginx (or any CDN like Cloudflare or AWS CloudFront) can see the plaintext HTTP content. This is not a security flaw, it's necessary. If you use a CDN to cache content, the CDN must decrypt it to read and store it.

#### mTLS or mutual TLS
In TLS, only the server authenticates itself to the client.<br>
In mTLS (Mutual TLS), the client also presents a certificate to the server.<br>
Both sides verify each other. Common in microservices architectures.

#### TLS termination: Nginx terminates TLS, backend is plain HTTP
Traffic from the client to Nginx is fully encrypted.<br>
Traffic from Nginx to the backend is unencrypted plaintext.<br>
Anyone on the internal network between Nginx and the backend can read the traffic.<br>
It is acceptable in a trusted internal network.

#### Nginx terminates TLS, re-encrypts to backend
Nginx decrypts the client traffic, optionally modifies it (add headers, cookies, cache), then re-encrypts it using a new TLS session to the backend.<br>
Decryption + re-encryption adds processing overhead. This is why cipher choice matters, ChaCha20 is currently among the fastest.

### TLS Passthrough
TLS passthrough means Nginx does not touch the TLS layer at all. It just forwards raw TCP packets (including the TLS handshake) directly to the backend.<br>
The backend handles the entire TLS session end-to-end with the client.<br>
It can be achieved by configuring Nginx at layer 4.

#### Disadvantages of Passthrough
Because Nginx cannot decrypt or inspect the content:<br>
No caching<br>
No header manipulation<br>
No connection sharing<br>
