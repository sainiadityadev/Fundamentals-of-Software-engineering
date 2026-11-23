# TCP

TCP uses ports to identify processes on a host — same concept as UDP.

| Feature           | UDP                              | TCP                              |
|-------------------|----------------------------------|----------------------------------|
| Connection        | Connectionless      (stateless)             | Connection-oriented (stateful)   |
| Reliability       | No delivery guarantee            | Reliable delivery                |
| Ordering          | No ordering guarantee            | Ordered data delivery            |
| Flow Control      | None                             | Yes                              |
| Congestion Control| None                             | Yes                              |
| Speed             | Lower protocol overhead          | Higher protocol overhead         |

### TCP segment
TCP segment header is 20 bytes by default, and can go up to 60 bytes with optional fields.
```
(Source IP, Source Port, Destination IP, Destination Port)
```

TCP is stateful, both client and server maintains state(knowledge about each other).<br>
This is called session, stored in memory.<br>

### Connection Establishment
```
Client (10.0.0.1)              Server (10.0.0.2)
       |                               |
       |------- SYN (seq=1000) ------->|   Step 1: Client sends SYN
       |                               |
       |<-- SYN-ACK (seq=5000) --------|   Step 2: Server replies with SYN-ACK
       |                               |
       |------- ACK ------------------>|   Step 3: Client sends ACK
       |                               |
       |     Connection Established    |
       |   (File descriptors created   |
       |    on both sides)             |
```
To establish a TCP connection, a **three-way** handshake is performed(`SYN`, `SYN-ACK`, `ACK`)<br>
After the handshake, a file descriptor (socket) is created on both client and server<br>
Every connection takes a finite amount of memory<br>
More connections = more RAM consumed.<br>
Once connected, the application encapsulates data into TCP segments and these TCP segments further encapsulated inside an IP packet.<br>

#### IP Packets path and TCP
IP packets have no fixed path<br>
This is why TCP segments can arrive out of order even though they were sent in order<br>
TCP handles reordering using sequence numbers

### Connection Termination
TCP connection remains open until either side wants to close the connection.<br>
Closing a TCP connection requires a **four-way** handshake.<br>
```
Client                          Server
  |                               |
  |-------- FIN ----------------->|   Step 1: Client initiates close
  |                               |
  |<------- ACK ------------------|   Step 2: Server acknowledges FIN
  |                               |
  |<------- FIN ------------------|   Step 3: Server sends its own FIN
  |                               |
  |-------- ACK ----------------->|   Step 4: Client acknowledges
  |                               |
  |  Connection Closed            |
```
Either side can initiate the close by sending a `FIN` segment<br>
Whoever initiates the closing, remains in `TIME_WAIT` for a period<br>
Why? To handle any old, delayed segments that might still be in transit.<br>
If the client closes → TIME_WAIT is on the client.<br>
If the server closes → TIME_WAIT is on the server.<br>


### Maximum Segment Size(MSS)
maximum amount of data (payload) that can be placed in a single TCP segment.<br>

### TCP Flow Control
Flow Control determines how much data a sender can transmit before receiving an acknowledgement.<br>

Without flow control, a sender might send one segment at a time:<br>
Send Segment 1 -> Wait for ACK<br>
Received ACK<br>
Send Segment 2 -> Wait for ACK ... 
This is slow and inefficient.<br>
Better is to Send multiple segments at once and receive one ACK for all of them.<br>

When TCP segments arrive at the receiver, they are placed into a receiver buffer.<br>
If the sender transmits too much data too fast, the buffer fills up.<br>
Full buffer → Packets are dropped — no exceptions.<br>
The receiver must inform the sender how much space is available in its buffer.<br>
The **Receiver Window (RWND)** is the amount of data the receiver can currently accept.<br>
This is also called Flow Control Window or Window Size<br>
It is communicated to the sender inside TCP segment headers.

### TCP Congestion Control 
Flow control deals with how much the receiver can handle.<br>
Congestion control deals with how much the network (middle boxes/routers) can handle.<br>
Sending one segment and waiting for an ACK is inefficient,<br>
Send as much data as the network and receiver can handle<br>
The receiver might be capable of handling large amounts of data, but the routers in between might not.<br> Congestion control protects the network.

A new window, **Congestion Window(CWND)** introduced for congestion control.<br>
So, the amount of unacknowledged data a sender can send,<br>
```
Effective Send Window = min(CWND, RWND)
```

### Pros of TCP
pros of TCP are exactly the cons of UDP.<br>
Guaranteed delivery, connection oriented, flow and congestion control.

### Cons of TCP
* TCP header alone is 20-60 bytes, consumes more bandwidth.
* TCP maintains state, consumes memory on server.<br>
TCP does too much at a low level, this motivated the invention of QUIC.
#### TCP Head-of-Line (HOL) Blocking – A Critical Limitation of TCP
A single TCP connection can be used to send multiple HTTP requests.<br>
Say, 4 HTTP requests to the same server, each fitting into one segment,
```
Segment 1 → Request 1
Segment 2 → Request 2
Segment 3 → Request 3
Segment 4 → Request 4
```
Now suppose Segment 1 is lost in transit, but Segments 2, 3, 4 arrive successfully.<br>

What happens?<br>
TCP requires in-order delivery.<br>
Even though segments 2, 3, and 4 have arrived, TCP cannot deliver them to the application until segment 1 arrives.<br>
The application is starved — it is blocked waiting for a single missing segment.<br>
This is called Head-of-Line (HOL) Blocking.<br>

Why Is This a Problem?<br>
HTTP Requests are stateless and independent of each other, Request 2 has nothing to do with Request 1.<br>
But TCP doesn’t know that, independent requests are blocked because of 1 missing segment.

#### Head-of-Line Blocking is a problem in HTTP/2
HTTP/2 introduced multiplexing ,the ability to send multiple independent requests over a single TCP connection.<br>
Imagine 10 requests are sent over the same TCP connection, and only the very first segment is lost.<br>
This introduces significant latency.

HTTP/2 suffers from TCP HOL blocking because it uses TCP.<br>
HTTP/3 solves this problem by replacing TCP with QUIC<br>

#### Practical Pitfall: Multiplexing DB Queries Over a Single TCP Connection
A backend service uses a single TCP connection to the database.<br>
Multiple SQL queries are sent over this one connection (multiplexed).<br>
Avoid this.
```
Segment 1 → Query 1
Segment 2 → Query 2
Segment 3 → Query 3
```
Databases don’t guarantee execution order,<br>
client cannot know which response corresponds to which query.<br>
Unless the protocol explicitly includes a query ID in the response (most databases don’t do this by default).

HOL Blocking again, If Segment 1 is lost, Segments 2 and 3 are blocked even if their queries are done.<br>
Rather use connection pooling for databases. Each query gets its own connection from the pool,

#### Practical Pitfall: VPN over TCP(TCP inside TCP)
If you use a VPN over TCP: you establish a TCP connection to the VPN server, <br> then encrypt and tunnel your traffic (which is also TCP) inside it.<br>
Result is TCP inside TCP.
This is bad, as we end up doubling everything<br>
Double flow control, Congestion control, double retransmission.<br>
Inner TCP retransmits → outer TCP also retransmits.<br>

VPNs should use UDP.

## Sockets, Connection and Kernel Queues
Notes for this topic are already in Operating system section.

## Connection establishment cost
Every operation in networking has a cost, and that cost is primarily latency.<br>
TCP 3-way handshake (SYN, SYN-ACK, ACK), takes time.<br>
Latency cannot be observed if devices are closer, but far apart introduces significant latency.<br>

#### Connection Pooling
Opening a new TCP connection on every request is expensive<br>
Solution is Connection pooling<br>
Pre-establish a set of connections which are open and ready<br>

#### Connection Pooling in Reverse Proxy
When the reverse proxy starts up, <br> it establishes connections to all backend servers in advance, before any client request arrives.

#### Connection Pooling in Database
Backend application maintains a pool of database connections that stay open.<br>
client request hits the backend:<br>
backend picks one connection from the pool and reserves it (no other request can use it).<br>
(Without reserving connections, you wouldn’t know which SQL response corresponds to which request)<br>
Sends the SQL query over that connection.<br>
Receives the response<br>
Release the connection back to pool<br>

## TCP Fast Open (TFO)
The standard TCP 3-way handshake involves: SYN → SYN-ACK → ACK<br>
During this handshake, the packets carry no actual data.<br>
TCP Fast Open (TFO) is a TCP extension that allows data to be sent in the SYN packet itself during the handshake, <br> by using a pre-shared authentication token called a TFO Cookie.<br>

#### How TFO works
First, Client and server establish a normal TCP connection.<br>
During this connection, server generates an encrypted cookie and sends it back to the client<br>
client stores this TFO cookie<br>
Client wants to open a new connection to the same server<br>
Client sends a SYN packet that includes:<br>
The stored TFO cookie (placed in the TCP options field)<br>
Actual application data (e.g., an HTTP request or TLS data)<br>
Server authenticates the cookie → verifies the client is trusted<br>
Server sends back SYN-ACK + response data in the same segment<br>

## TCP Tunneling
**What if we want to access a resource, but cannot reach it directly because they are not publicly accessible or Firewall or Private network?**<br>
TCP Tunneling is process of encapsulating content (packets) from protocol A inside another protocol B, <br> usually because protocol A is blocked or unavailable.<br>
TCP tunneling is like a smuggling technique. Open a legitimate TCP connection and hide another TCP connection’s data inside it.

### SSH Tunneling
SSH tunneling is a way to achieve TCP tunneling.

We can reach a server through SSH port 22, but postgresql port 5432 is not publicly accessible.<br>
So client open a SSH(TCP) connection to Port 22.<br>
Client also creates a local port(say 5433) on its machine, this local port is entrance to the tunnel.<br>
*(It's like, "Hey SSH, listen on my laptop's port 5433, whenever traffic arrives there forward it through the SSH tunnel to the server)*<br>
Client creates a request as if it's meant for postgresql port 5432, creates a TCP packet and send it to local port.<br>
This TCP packet becomes payload of the SSH connection.<br>
This is Local port forwarding (`-L`) which allows us to access a remote resource, that we normally cannot reach.<br>