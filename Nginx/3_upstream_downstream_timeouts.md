# Upstream and Downstream Timeouts
#### Why do timeouts matter?
Security: slow or malicious clients hold a connection.<br>
Each connection consumes memory, file descriptor, CPU cycle.

![Home Network](images/nginxstream.png)
Upstream and downstream describe direction relative to a component.<br>
**Upstream** is the component Nginx sends a request to. Here, Backend server is Nginx's upstream server.<br>
**Downstream** is the component sending the request to Nginx. Here, the client is downstream of Nginx.

**Configuring the timeouts depends on use case,**<br>
**HTTP request-response, SSE streams, Websocket**<br>
**Misconfiguring may break the stream.**<br>

## Nginx Downstream Timeouts

#### `client_header_timeout`
How long Nginx waits for the client to send the complete HTTP request headers, after connection established.
By default it is 60 seconds.
If the client doesn't deliver all headers within 60 seconds (by default), Nginx closes the connection and responds with 408.

#### `client_body_timeout`
When a client sends an HTTP request with a large body, data arrives in chunks over time.<br> Nginx must hold a connection open while waiting for all those chunks to arrive.<br>
`client_body_timeout` means the gap between any two consecutive chunk reads must not exceed the configured value.
By default it is 60 seconds.

#### `send_timeout`
When backend sends a large response, it sends data in chunks<br>
Nginx receives the chunks from upstream server and send it to client<br> Nginx must hold a connection open while sending all chunks to client.<br>
`send_timeout` means the gap between two consecutive chunk sent, must not exceed configured value.<br>
Either the client is slow or backend is slow.<br>
By default it is 60 seconds.

#### `keepalive_timeout`
In HTTP 1.0, each HTTP request must have its own dedicated TCP connection.<br>
Creating a new TCP connection everytime is an overhead, to make thing efficient, <br>reuse existing TCP connection for other HTTP requests, so introduced HTTP keep-alive header `Connection: Keep-alive`.<br>
In HTTP 1.1, `Connection: keep-alive` is default.<br>
But it creates a problem of thousands of client opening idle connections, which occupy memory, file descriptors, CPU cycle.<br>
So, `keepalive-timeout` means if no request comes in over this connection for X seconds, close it.<br>
By default, it is 75 seconds in Nginx.<br>
If Static website, user browses briefly, keep timeout short.<br>
If Active single-page app with frequent API calls, keep timeout longer.<br>


## Nginx Upstream Timeout
Timeouts that govern how Nginx, as a reverse proxy, communicates with Upstream servers.<br>

#### `proxy_connect_timeout`
max amount of time Nginx will wait when trying to establish a TCP connection to a backend server.

#### `proxy_send_timeout`
When a client sends an HTTP request with a large body, data arrives in chunks over time.<br>
Nginx writes those chunks to backend server<br>
`proxy_send_timeout` means gap between two consecutive write to backend must not exceed X seconds.<br>
**Note: Nginx may buffer the packets.**

#### `proxy_read_timeout`
Upstream server sends data in chunks, `proxy_read_timeout` means how long Nginx waits between two consecutive chunks from upstream server.<br>
Configure read timeout based on use case,<br> By default it is 60 seconds.<br>
**HTTP request-response**, recommended timeout is small, 1 to 5 seconds.<br>
**Server Sent Events(SSE)**, <br>
the problem here is, Nginx has no way to distinguish between:<br>
The backend is quiet because there's no new SSE event yet<br>
The backend is quiet because it has been crashed<br>
So recommended read timeout in case of SSE is very large.<br>
**WebSockets**, also share the same concern as SSE, so here also recommended read timeout is very large.<br>

#### `proxy_next_upstream_timeout`
Nginx sends a request to a backend server, it is not responding(may be crashed)<br>
So `proxy_next_upstream_timeout` how long Nginx should keep trying to forward a client's request to alternative upstream servers.

## Points to remember
### Buffering
By default, Nginx Buffers the downstream request and upstream response.<br>
Disable it using `proxy_request_buffering off` and `proxy_buffering off`.<br>
Buffering protects slow clients/backends, but breaks streaming (SSE, WebSockets) unless disabled.

### Request body handling
By default Nginx allows 1MB request body, <br>
if `Content-length` header exceeds it, Nginx returns `413`.

### Upstream connection
By default Nginx talks HTTP/1.0 to upstream servers.<br>
and that's why HTTP keep-alive won't work, unless we set,<br>
`proxy_http_version 1.1` and `proxy_set_header Connection keep-alive`

### Forwarded Headers
Client sends request to Nginx and Nginx forwards the request to backend<br>
Nginx forwards the original request headers mostly as-is, but some information about the original client gets lost or overwritten, because Nginx(not original client) is talking to backend<br>
By default upstream server sees Nginx's IP and HTTP scheme,<br>
if we want values from the downstream request, we must set
```
proxy_set_header Host              $host;
proxy_set_header X-Real-IP         $remote_addr;
proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
```
`proxy_set_header` allows to inject original headers.<br>

```
proxy_set_header Host              $host;
```
Custom header `Host` representing `$host`, the hostname from original request.<br>
Otherwise upstream backend may see Nginx address `Host: 127.0.0.1` 

```
proxy_set_header X-Real-IP         $remote_addr;
```
add a custom `X-Real-IP` header representing client's IP and `$remote_addr` is the IP address of client.

```
proxy_set_header X-Forwarded-Proto $scheme;
```
The custom header `X-Forwarded-Proto` tells the upstream whether the original request was HTTP or HTTPS.<br>
`$scheme`: `http` or `https` <br>
if nginx terminates TLS, upstream by default thinks everything is plain HTTP.<br>

#### Underscore(`_`) headers
By default, NGINX silently drops HTTP headers that contain underscores<br>
enable it using `underscores_in_headers on`

### Security
`add_header` allows to set headers in the upstream response.(response Nginx sends to the client).<br>
```
add_header X-Frame-Options DENY always;
```
`X-Frame-Options` controls whether your page can be loaded inside an `<iframe>` on another site.<br>
`DENY`: No one can open it in `iframe`<br>
`SAMEORIGIN`: only pages from your own domain can `iframe` it.