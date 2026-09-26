# Nginx architecture

### The Master process
When Nginx starts, the first thing it creates is the master process.<br>
Master process doesn't handle web traffic, instead, it:<br>
Read and validate nginx configuration(`nginx.conf` file)<br>
Spawn and manage worker processes.<br>
If disk cache is configured, two cache management process are also create: Cache loader and Cache manager.

By default, Nginx runs in auto mode, `worker_processes auto;`<br>it detects how many logical cores are available in OS and creates exactly that many worker processes, one per logical core.

### The worker process
The worker processes actually handle client connections, parse HTTP requests, TLS decryption, communicate with backends, read files, and send responses.

#### Why exactly one process per hardware core?

HTTP parsing, decryption are CPU bound operations.<br>
**A CPU-bound process spends most of its time executing instructions, so 1:1 ratio of worker to CPU makes sense here, each worker gets a dedicated core.**<br>
An I/O-bound process spends most of its time waiting, like waiting for a disk read, a database query, a response from an upstream server. <br> During this waiting time, the CPU is idle. In this case, you could have more workers than cores, because they won't all need the CPU simultaneously.<br>
Nginx handles this elegantly through non-blocking I/O, epoll and event loops.

When the OS has more runnable processes than CPU cores, it has to context switch, save state of current process and load the next process, this is overhead. <br> **Too many worker processes means too many context switches, degrading performance. <br>The 1:1 ratio directly avoids this, minimizes context switching.**

## Connection management

The OS Kernel manages 2 Queues, SYN queue and ACCEPT queue.<br>
Nginx doesn't manage raw TCP, kernel does.<br>
TCP 3-way handshake is required before any data gets exchanged.<br>
Client send SYN, Kernel receives SYN, matches it with Nginx listening socket and store in SYN queue, and replies back with SYN-ACK.<br>
Client receives SYN-ACK, replies back with ACK.<br>
Now kernel moves connection from SYN queue to ACCEPT queue.<br>
One of the worker process calls `accept()` → picks up the connection → kernel creates a file descriptor (`fd`) for it.

### Worker competition for connection
Multiple worker processes all listen on the same port. When a new connection arrives in the ACCEPT queue, workers compete to accept it.<br> Here Nginx has two models:<br>
**All workers listen on the same port:** kernel decides which worker gets the connection (using mechanisms like `SO_REUSEPORT`)<br>
**The master process accepts connections** and sends file descriptors directly to a specific worker.

### One worker process handles many connections
A single worker process can handle thousands of simultaneous connections. It does this through an event loop using the OS's I/O notification mechanisms (`epoll` on Linux, `kqueue` on macOS).<br>
Rather than blocking on a single connection waiting for data, the worker registers all its connections with the kernel and gets notified when any of them have data ready.<br> This is non-blocking, event-driven I/O and is the secret to Nginx's scalability.

### Reading and parsing the Request
TCP connection established, now client sends GET request for an HTML page.<br>
Bytes arrive from the NIC and placed in Kernel's receive buffer.<br>
Kernel does not push this data to Worker process, instead it notifies the worker process through `epoll` that data is available.<br>
Worker then call `read()` system call on FD, Kernel copies the data from receive buffer to user space memory.<br>
Worker first decrypt(TLS) the data, then parses the raw bytes as an HTTP request. It identifies the method (GET), headers and body if present.(All these task are CPU intensive)<br>
Worker determines what to do, read an HTML file from disk. It performs a disk I/O operation (asynchronous to avoid blocking).<br>
Worker constructs the HTTP response (status line + headers + body) and calls `write()` on the connection. The data goes to the kernel's send buffer, and the kernel transmits it to the client over TCP.

**HTTP/2 and HTTP/3 are more expensive to parse than HTTP/1.1**<br>
If a worker is handling HTTP/2 connections with TLS, it's doing heavy cryptographic and parsing work. Having that process share a core with another process, causing context switches and cache misses.

### Backend Connection pooling
Consider nginx as a load balancer.<br>
When a reverse proxy like nginx receives a request and needs to forward it to a backend origin server, it must establish a TCP connection and often a TLS handshake.<br>
Establishing connections is expensive, To avoid doing this for every single request, proxies maintain a connection pool.<br>
Connection pool is a set of already-established, ready-to-use connections to the backend. When a new request comes in, you grab a free connection from the pool, use it, and return it when done.

**Each worker process has a set of connection pool.**

### Limitation of Nginx architecture and Cloudflare's Pingora
Cloudflare is one of the largest CDN and DDoS protection providers.<br>
#### what Cloudflare actually does?
When a website like StackOverflow wants to use Cloudflare, they point their DNS records to an IP address, to Cloudflare's servers instead of their own.<br>
From that point forward:<br>
Every user who types "stackoverflow.com" gets routed to a Cloudflare server, not directly to StackOverflow's origin servers.<br>
Cloudflare terminates the TCP connection, also terminates TLS. It decrypts the request, reads it, and decides what to do.<br>
It checks its cache: "Has anyone requested this exact resource before?" If yes, serve it directly. If no, forward the request to the actual origin server<br>
Cloudflare handles trillion of requests. They must handle each single request efficiently at such scale.<br>

#### Connection pooling problem
When nginx receives a request, it must establish a TCP connection and  TLS handshake with backend servers.<br>
Establishing connections is expensive, therefore, proxies maintain a connection pool.<br>
Each worker process maintains its own independent connection pool. There is no shared connection pool.<br>
If worker process A has 10 idle connections, and worker process B receives a request and has 0 available connection in the pool.<br>
Worker B must establish a new TCP connection to the backend. Worker A's connection are inaccessible to worker B.<br>
Here shared memory can be created between processes, but it requires mutex synchronization overhead, Nginx doesn't do this for connection pools.<br>
At Cloudflare's scale, thousands of unnecessary TLS handshakes per second are happening. This results in multiple network round trips, wasted CPU time and latency.<br>

#### Multiprocessing VS Multithreading
On Linux, processes and threads are implemented very similarly at the kernel level.<br>
But there's a fundamental difference in the memory sharing model:<br>
Threads within the same process share same memory and heap.<br>
Processes have separate virtual address spaces.<br>
Nginx uses multiprocessing and Pingora uses multithreading.<br>

#### Work stealing
Work stealing is a technique used in thread pools and task queue.<br>
Each CPU core has its own queue of tasks. When a core finishes all its tasks and goes idle, instead of doing nothing, it "steals" pending tasks from another core's queue.<br>
Go Runtime, Java ForkJoinPool uses it.<br>
Pingora also uses work stealing.

#### Why not use Envoy or Linkerd?
Envoy is a proxy written in C++, designed for service mesh use cases with HTTP/2 and gRPC support built in.<br> Linkerd is another service mesh proxy.<br>
Cloudflare will hit architectural limitation for these also.<br>

#### What Pingora does?
All threads in Pangora share one connection pool rather than having isolated per-thread or per-process pools.<br>
When any thread needs a backend connection, it pulls from the global pool and returns the connection when done.<br>
Work stealing, Threads can steal tasks from overloaded threads.