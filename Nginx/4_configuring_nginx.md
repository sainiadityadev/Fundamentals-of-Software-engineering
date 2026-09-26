# Nginx Configuration

Nginx configuration is organized in nested contexts(blocks) containing directives (key value).<br>

```
events {
    worker_connections 768;
}


http {

    client_max_body_size 10m;
    server_tokens off;
    gzip on;
    include /etc/nginx/conf.d/*.conf;
	include /etc/nginx/sites-enabled/*;
    access_log /var/log/nginx/access.log;

    upstream app1_backend {
        server 127.0.0.1:2222;
        server 127.0.0.1:3333;
    }

    upstream app2_backend {
        server 127.0.0.1:4444;
        server 127.0.0.1:5555;
    }

    server {
        listen 8080;

        location /app1 {
            proxy_pass http://app1_backend
        }

        location /app2 {
            proxy_pass http://app2_backend
        }
    }

    server {
        listen 443 ssl;
        ssl_certificate      /path/to/fullchain.pem;
        ssl_certificate_key  /path/to/privkey.pem;  
        server_name sainiaditya.in www.sainiaditya.in
        root /home/aditya/documents/;

        location /site1 {
            root /home/aditya/documents;
        }

        location /images {
            root /home/aditya;
        }
    }
}
```

#### `events {}` context
How Nginx handles connection at OS level.<br>
Like here we have `worker_connections`, how many simultaneous connections each worker process can handle.

#### `http {}` context
`http` block contains everything related to HTTP-based communication.<br>

#### `server {}` context
This block defines one site.<br>
We can define multiple `server` blocks inside the `http` context. Each one is an independent virtual server that can listen on a different port.


#### `location {}` context
Inside `server` we have `location` block, which matches URL prefix.


```text
https://sainiaditya.in/api/users
        └─────┬──────┘└───┬────┘
          server       location
```

#### `upstream {}` context
Its a block containing pool of backend servers.<br>
When no algorithm is explicitly specified, Nginx uses round robin by default.<br>

### Regex expression in `location` block
```
location ~ \.jpg$ {
    return 403;
}
```
This pattern matches any URL that ends in `.jpg` (like `/images/photo.jpg`).<br>
If a request URL matches this regex, Nginx executes the block and it returns HTTP status `403` Forbidden.

Using this we can prevent access to restricted files<br>
Block access to `.env` files (which contain secrets), `.log` files, `.sql` database backup files.

## Nginx as Layer 7 Websocket proxying
For an HTTP request, TCP connections to backend are pooled and shared.<br>
After request-response completes, the backend connection is reused for another client.<br>
But once a WebSocket connection is established, that TCP connection to backend is reserved for that client for the duration of the session. It cannot be shared.<br>
If 10,000 simultaneous websocket users, we have 10,000 TCP connections open to backend.<br>
This is why WebSocket infrastructure has different scaling technique than regular HTTP services.

```
upstream ws_app {
    server backend1:port;
    server backend2:port;
}

upstream ws_chat {
    server backend3:port;
    server backend4:port;
}

server {
    listen 80;

    location /app {
        proxy_pass http://ws_app;
        proxy_http_version 1.1;
        proxy_set_header Upgrade websocket;
        proxy_set_header Connection "Upgrade";
        proxy_set_header Host $host;
    }

    location /chat {
        proxy_pass http://ws_chat;
        proxy_http_version 1.1;
        proxy_set_header Upgrade websocket;
        proxy_set_header Connection "Upgrade";
        proxy_set_header Host $host;
    }
}
```
#### HTTP request smuggling
Its an attack where an attacker crafts ambiguous HTTP requests and<br> if Nginx is configured to upgrade any protocol (not just WebSocket), the attacker might upgrade to another protocol.<br>
Always specify the upgrading protocol, `websocket`, not `$http_upgrade`

## Scaling Nginx
### Why Does Nginx Become Overloaded?
Every client that connects to Nginx creates a TCP connection which consumes memory.<br>
As 1000s of client connects simultaneously, it can exhaust the RAM of server.<br>
When bytes arrives on TCP connection, parsing to HTTP request is CPU bound operation.<br>
If TLS is used, cryptographic operation are also CPU bound operation.<br>
All of this adds up and eventually server gets overloaded.<br>
Virtual IP and VRRP is one of the technique used in scaling.<br>
#### How Many Backend Servers Do You Actually Need?
it's not about client count, it's about resource utilization.<br>
CPU-Bound workloads: The bottleneck is processor usage.<br>
I/O-Bound workloads: The bottleneck is waiting for I/O, here one server can handle thousands of connections<br>

#### Listener Thread and What Happens at 100% CPU
When a client tries to connect to a server, the OS places the connection in an accept queue.<br> The server's listener thread is responsible for pulling connections from this queue and handing them to the application.<br>
If the CPU is at 100%:<br>
The listener thread gets little to no CPU time<br>
New connections sit in the queue and eventually time out<br>
The server appears unresponsive even though it's technically "online"<br>
This is why CPU utilization is a key signal for when you need to scale out<br>
Docker containers are also used for scaling unit.