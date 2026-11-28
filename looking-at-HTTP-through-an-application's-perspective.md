**Why I Started Looking at HTTP Through an Application's Perspective**

HTTP/1.1, HTTP/2, and HTTP/3 are often explained through their individual features: multiplexing, connection reuse, TCP head-of-line blocking, QUIC, and so on. I could understand each concept individually, but understanding how these differences actually affect an application wasn't as intuitive.

Things started clicking when I decided to use an e-commerce checkout flow to explore how the same application behaves under HTTP/1.1, HTTP/2, and HTTP/3.

**How HTTP/1.1 loads the checkout page?**

Multiple TCP connections to support concurrent requests, with sequential exchanges on each connection.

**Browser requests /checkout**. The browser establishes a TCP connection with the server. TCP provides reliable, ordered delivery of data between the client and server.

**Server returns the HTML response**. The browser receives HTML containing references to CSS and JavaScript resources.

**Browser parses the HTML and discovers additional resources**. It downloads the required CSS and JavaScript files and executes the JavaScript.

**JavaScript initiates multiple API requests.** For example, requests for order details, items, shipping information, and available payment methods. 

**Browser handle these multiple requests concurrently by opening multiple connections**. HTTP/1.1 typically handles requests sequentially on a single connection. Although HTTP pipelining is supported by the specification, browsers generally don't rely on it for concurrency.To avoid waiting for one request-response exchange to complete before sending another, browsers commonly open multiple TCP connections to the same server, subject to per-origin connection limits.

The number of concurrent requests is constrained by the browser's per-origin connection limits. Requests that cannot use an available connection must wait.Since, HTTP/1.1 supports persistent connections, the browser reuses an established TCP connection for subsequent requests instead of establishing a new connection every time.

![HTTP/1.1](images/HTTP1.png)

```
 Limitation - The number of concurrent requests is constrained by the browser's per-origin connection limits. Requests that cannot use an available connection must wait.
```

**How HTTP/2 loads the same checkout page?**

**Browser establishes a TCP connection with the server**. HTTP/2 uses TCP for reliable, ordered delivery of data.

**Server returns the HTML response**. The browser parses the HTML, discovers CSS and JavaScript resources, downloads them, and executes the JavaScript.

**JavaScript initiates multiple API requests**. For example, requests for order details, items, shipping information, and available payment methods.

**HTTP/2 uses multiplexing to support concurrent requests on single TCP connection**. The client creates a separate stream for each request, assigning each stream a unique ID. Multiple streams can share a single TCP connection. This ability to handle multiple concurrent streams over one connection is called multiplexing.

For example:

| Request Stream | ID | 
| --- | --- | 
| GET /v1/orders/123 | 1 | 
| GET /v1/orders/123/items | 3 | 
| GET /v1/fulfillment/123 | 5 | 
| POST /v1/payments/123 | 7 | 

**HTTP/2 breaks HTTP messages into smaller binary frames**. Frames belonging to different streams can be interleaved and transmitted over the same TCP connection.For example, frames from the order request can be followed by frames from the items request, without waiting for the entire order request to finish transmitting.

```
An HTTP request is converted to multiple frames. 

For example:
GET /v1/orders/123

The client creates a HEADERS frame containing the HTTP request headers, such as:
- :method: GET
- :path: /v1/orders/123
- :scheme: https
- :authority: example.com

If a request has a body, such as a POST request, that body is carried in one or more DATA frames associated with the same stream.

```

**HTTP/2 uses independent stream processing**. HTTP/2 allows the server to process requests independently and send response frames on their corresponding streams. Frames from different streams can be interleaved, and responses do not necessarily arrive in the same order in which requests were initiated.

![Diagram description](images/HTTP2.png)


```
Limitation – TCP Head-of-Line Blocking: Although HTTP/2 supports multiplexing at the application layer, it still relies on TCP for reliable, ordered delivery. If a TCP packet is lost, TCP cannot deliver subsequent bytes to the application until the missing bytes have been received. This can delay data delivery across all streams, even when the data belongs to unrelated requests.
```

![Diagram description](images/HTTP2_error.png)

**How HTTP/3 loads the same checkout page?**

**Browser establishes a QUIC connection with the server**. Unlike HTTP/1.1 and HTTP/2, which use TCP, HTTP/3 uses QUIC over UDP for transport.

**QUIC integrates the transport and TLS 1.3 cryptographic handshakes**. This typically allows a new connection to be established in 1 RTT. It also supports 0-RTT data when resuming a previous connection, subject to replay-safety restrictions.

**Server returns the HTML response**. The browser parses the HTML, discovers CSS and JavaScript resources, downloads them, and executes the JavaScript.

**JavaScript initiates multiple API requests**. For example, requests for order details, items, shipping information, and available payment methods.

**HTTP/3 uses multiplexing to support concurrent requests over a single QUIC connection**. Similar to HTTP/2, it uses a separate stream for each request. QUIC assigns each stream a unique stream ID.

**HTTP/3 breaks HTTP messages into smaller binary frames**. For example, HEADERS frames carry request headers, while DATA frames carry request or response bodies. These frames are carried within their corresponding QUIC streams.

**QUIC provides independent, ordered delivery for each stream.** The server processes requests and sends responses on their corresponding streams. Responses can be delivered independently, without necessarily following the order in which requests were initiated.

![Diagram description](images/HTTP3.png)

**HTTP/3 avoids TCP-level head-of-line blocking**. Unlike HTTP/2, packet loss affecting one stream doesn't prevent other streams from delivering their data.

```
Order stream: Waits for its missing data to be retransmitted.
Items stream: Can continue receiving data.
Shipping stream: Can continue receiving data.
Payment stream: Can continue receiving data.

```
![Diagram description](images/HTTP3_error.png)

**HTTP/3 supports connection migration**. If the client's device switches networks, such as moving from Wi-Fi to cellular, QUIC can migrate the existing connection to the new network path without necessarily establishing an entirely new connection.

```
What HTTP/3 improves:
- TCP-level head-of-line blocking across streams.
- Connection establishment latency.
- Connection continuity across certain network changes.
```

**Deep Dive: How Connection Establishment Impacts HTTP Performance**

So far, we've looked at how HTTP/1.1, HTTP/2, and HTTP/3 manage connections, multiplex requests, and handle packet loss.

But before the browser can exchange application data with the server, it needs to establish a connection.This introduces another important performance consideration: connection establishment latency.

Every network round trip takes time. The number of round trips required to establish a connection determines how quickly the browser can begin sending HTTP requests.

Let's assume the browser is communicating with a server over a network with an RTT of 100 ms.

**How would the three protocols perform?**

HTTP/1.1: Establishing a new HTTPS connection would involve a TCP handshake followed by a TLS handshake. Multiple connections can repeat connection-establishment overhead.

HTTP/2: Multiple requests can reuse one TCP connection, avoiding the need to establish separate connections for each request. However, the initial TCP and TLS handshakes still contribute to connection latency.

HTTP/3: QUIC combines transport and TLS 1.3 handshake functionality, typically allowing a new connection to be established in one RTT. Resumed connections can also support 0-RTT data under specific conditions. Instead of waiting for a full handshake round trip before sending requests, the client uses cached session parameters to send the very first packet when reconnecting. 

HTTP/3 can therefore reduce connection-establishment latency, particularly for new connections and resumed sessions. However, actual application performance also depends on server processing time and application-level dependencies.

**Final Thoughts**
HTTP/1.1, HTTP/2, and HTTP/3 solve the same fundamental problem: enabling communication between clients and servers. However, the way they manage connections, multiplex requests, and handle network conditions has evolved significantly.

However, protocol evolution doesn't mean applications can switch to newer versions overnight. Compatibility, infrastructure, deployment constraints, and real-world network conditions all influence how much of a performance improvement a protocol upgrade actually delivers.
