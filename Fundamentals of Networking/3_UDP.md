# UDP

### What problem does TCP and UDP solves?
IP can only address a host (machine)<br>
IP has no concept of processes or applications running on that host<br>

TCP and UDP introduces the concept of ports, which allows addressing specific process on a host.

#### UDP Datagram is a tuple
UDP header is of 8 bytes.<br>
UPD datagram is encapsulated inside an IP packet.<br>
The IP packet does not care about the contents, it just carries it
```
(Source IP, Source Port, Destination IP, Destination Port)
```
#### Use cases of UDP
* Video Streaming, Online games
* VPN (Why not TCP for VPN? → TCP inside TCP causes TCP Meltdown)
* DNS (DNS uses UDP because queries are small and fast)
* WebRTC (Browsers do not expose raw UDP sockets directly, WebRTC provides an abstraction that uses UDP)

#### Pros of UDP
* **Stateless**: No connection state is stored on the server or router about a UDP session, therefore uses less memory.<br>
Contrast with TCP, which stores sequence numbers, buffers, flow control state, etc.
* **Connectionless**: No handshake required before sending data, low latency and fast.

#### Cons of UDP
* **No Acknowledgement(ACK)**: Sender has no confirmation that the packet arrived.<br>
Do not use UDP for database applications.
* **No Guaranteed delivery**: Packets may be lost, may not arrive in order.
* **No flow control**: sender has no knowledge of the receiver’s buffer size,<br>
Sender send 800 packets when the server can only handle 7 → buffer overflow / packet drop.<br>
TCP handles this by receive window.
* **No Congestion control**: UDP has no awareness of network congestion<br>
Routers along the path may be overwhelmed, but UDP keeps sending<br>

