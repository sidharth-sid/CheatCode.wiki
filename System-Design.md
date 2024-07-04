# 1. API Protocols
[ByteByteGo](https://github.com/ByteByteGoHq/system-design-101?tab=readme-ov-file#rest-api-vs-graphql)

https://assets.bytebytego.com/ByteByteGo-Big-Archive-System-Design-2023.pdf

![image](https://github.com/sidharth-sid/CheatCode/assets/43243364/127daa40-0c22-463d-bacc-6888c5f13ab9)
![image](https://github.com/sidharth-sid/CheatCode/assets/43243364/a9cf39ca-39c1-4f62-8e36-ac204a281c73)

## 1.  REST API
Features:
 - Easy, simple, stateless,  use http/https protocols
Cons:
 - Over-fetching & under fetching data
 - need multiple API request for a data model , which increases latency

## 2.  WEBHOOKS
Features:
 - custom HTTP callbacks triggered by specific events within an application
 - they enable near-real-time communication between systems, eliminate the need for constant polling and hence saving computing power and bandwidth

## 3.  GRAPHQL
Features:
 - developed Facebook
 - More flexible and single API can get all data you need
 - FE controls the data that they need to fetch, precise data retrieval
 - strongly typed architecture
 - solves the problem of over-fetching and under-fetching
 - supports real-time updates through subscriptions keeping client updated in real time
Cons:
 - challenges for one the freedom it offers to front-end developers can sometimes overload the back end
 - Due to Dynamic nature and being POST , caching becomes trickier, making it harder to optimize performance.

## 4.  SOAP
Features:
- a protocol with strict standards and robust building features 
- Though outdated proves valuable in certain contexts with it strict standards strong typing and security features including authentication authorization and encryption
- suited for Enterprise environments it shines in Industries such as Financial Services Healthcare and governmentsectors where contractual compliance and data Integrity are essential 

## 5.  gRPC
RPC (Remote Procedure Call) is called “remote” because it enables communications between remote services when services are deployed to different servers under microservice architecture. 
Features: 
 - created by Google, 2016
 - build on HTTP 2
 - modern high performance protocol for comms b/w services
 - define protocol buffers to define service methods and msg formats (encode and send data over wire)
 - low latency , high throughput, support for multiple languages 
-  good choice for distributed systems in data centers
 - language agnostic
While gRPC could support other  encoding formats like JSON,  Protocol Buffers provide several advantages that  make it the encoding format of choice for gRPC. The structure of the data over the  wire is defined in a proto file. A gRPC service is also defined in a proto file by  specifying RPC method parameters and return types.The same tooling is used to generate gRPC  client and server code from the proto file.

Cons 
No browsers currently provide the level of control required over web requests  to support a gRPC client. It is possible to make gRPC calls from  a browser with the help of a proxy.
![image](https://github.com/sidharth-sid/CheatCode/assets/43243364/b1b0e79e-dca9-401a-8f56-020e003543d2)
Step 1: A REST call is made from the client. The request body is usually in JSON format.

Steps 2 - 4: The order service (gRPC client) receives the REST call, transforms it, and makes an RPC call to the payment service. gRPC encodes the client stub into a binary format and sends it to the low-level transport layer.

Step 5: gRPC sends the packets over the network via HTTP2. Because of binary encoding and network optimizations, gRPC is said to be 5X faster than JSON.

Steps 6 - 8: The payment service (gRPC server) receives the packets from the network, decodes them, and invokes the server application.

Steps 9 - 11: The result is returned from the server application, and gets encoded and sent to the transport layer.

Steps 12 - 14: The order service receives the packets, decodes them, and sends the result to the client application.

## 6.  MQTT
## 7.  SSE
## 8.  AMQP
## 9.  EDI
## 10. EDA
## 11. WEBSOCKETS
Features:
- persistent load bi-directional connection between client and server to facilitate real-time data transfer this makes websocket ideal for applications
where instant updates are critical, such as chat applications online gaming and trading platforms
![image](https://github.com/sidharth-sid/CheatCode/assets/43243364/603eee61-e721-4449-9b9a-c492ca51db68)

Assume we run an eCommerce website. The clients send orders to the order service via the API gateway, which goes to the payment service for payment transactions. The payment service then talks to an external payment service provider (PSP) to complete the transactions. 

There are two ways to handle communications with the external PSP. 

1. Short polling 
After sending the payment request to the PSP, the payment service keeps asking the PSP about the payment status. After several rounds, the PSP finally returns with the status. 

Short polling has two drawbacks: 
* Constant polling of the status requires resources from the payment service. 
* The External service communicates directly with the payment service, creating security vulnerabilities. 

2. Webhook 

We can register a webhook with the external service. It means: call me back at a certain URL when you have updates on the request. When the PSP has completed the processing, it will invoke the HTTP request to update the payment status.
In this way, the programming paradigm is changed, and the payment service doesn’t need to waste resources to poll the payment status anymore.
What if the PSP never calls back? We can set up a housekeeping job to check payment status every hour.
Webhooks are often referred to as reverse APIs or push APIs because the server sends HTTP requests to the client. We need to pay attention to 3 things when using a webhook:
* We need to design a proper API for the external service to call.
* We need to set up proper rules in the API gateway for security reasons.
* We need to register the correct URL at the external service.

# 2. REST API vs. GraphQL
- REST
The downside is that it may require multiple roundtrips to assemble related data from separate endpoints.

- GraphQL
Provides a single endpoint for clients to query for precisely the data they need.
Clients specify the exact fields required in nested queries, and the server returns optimized payloads containing just those fields.
Supports Mutations for modifying data and Subscriptions for real-time notifications.
Great for aggregating data from multiple sources and works well with rapidly evolving frontend requirements.
However, it shifts complexity to the client side and can allow abusive queries if not properly safeguarded
Caching strategies can be more complicated than REST.
The best choice between REST and GraphQL depends on the specific requirements of the application and development team. GraphQL is a good fit for complex or frequently changing frontend needs, while REST suits applications where simple and consistent contracts are preferred.

# 3. How to improve API performance?
![image](https://github.com/sidharth-sid/CheatCode/assets/43243364/9f3fa527-9122-4265-b8c8-86e9049f269c)

* Pagination
This is a common optimization when the size of the result is large. The results are streaming back to the client to improve the service responsiveness.

* Asynchronous Logging
Synchronous logging deals with the disk for every call and can slow down the system. Asynchronous logging sends logs to a lock-free buffer first and immediately returns. The logs will be flushed to the disk periodically. This significantly reduces the I/O overhead.

* Caching
We can store frequently accessed data into a cache. The client can query the cache first instead of visiting the database directly. If there is a cache miss, the client can query from the database. Caches like Redis store data in memory, so the data access is much faster than the database.

* Payload Compression
The requests and responses can be compressed using gzip etc so that the transmitted data size is much smaller. This speeds up the upload and download.

* Connection Pool
When accessing resources, we often need to load data from the database. Opening the closing db connections adds significant overhead. So we should connect to the db via a pool of open connections. The connection pool is responsible for managing the connection lifecycle.

# 4. HTTP 1.0 -> HTTP 1.1 -> HTTP 2.0 -> HTTP 3.0 (QUIC)

![image](https://github.com/sidharth-sid/CheatCode/assets/43243364/c1411b78-ad7f-4d8c-b0d1-6a31cd70f726)

- HTTP 1.0 was finalized and fully documented in 1996. Every request to the same server requires a separate TCP connection.

- HTTP 1.1 was published in 1997. A TCP connection can be left open for reuse (persistent connection), but it doesn’t solve the HOL (head-of-line) blocking issue.

- HOL blocking - when the number of allowed parallel requests in the browser is used up, subsequent requests need to wait for the former ones to complete.

- HTTP 2.0 was published in 2015. It addresses HOL issue through request multiplexing, which eliminates HOL blocking at the application layer, but HOL still exists at the transport (TCP) layer.

- As you can see in the diagram, HTTP 2.0 introduced the concept of HTTP “streams”: an abstraction that allows multiplexing different HTTP exchanges onto the same TCP connection. Each stream doesn’t need to be sent in order.

- HTTP 3.0 first draft was published in 2020. It is the proposed successor to HTTP 2.0. It uses QUIC instead of TCP for the underlying transport protocol, thus removing HOL blocking in the transport layer.

QUIC is based on UDP. It introduces streams as first-class citizens at the transport layer. QUIC streams share the same QUIC connection, so no additional handshakes and slow starts are required to create new ones, but QUIC streams are delivered independently, so in most cases, packet loss affecting one stream doesn't affect others. This is how QUIC eliminates the head of line blocking at the transport layer.
QUIC is designed for mobile heavy internet usage. People carrying smartphones constantly switch from one network to another
as they move about their day. With TCP, the handoff of one connection from one network to another is sluggish .QUIC implements a concept called connection ID, which allows connections to move between IP addresses and network interfaces quickly and reliably.

# 5. HTTP status codes
![image](https://github.com/sidharth-sid/CheatCode/assets/43243364/e3c738a6-b000-472b-ba5b-6b1a34446a0a)
200 OK means everything went  well on the server side.
201 Created is another thumbs up,  for when something new was created. Example an API that adds user profiles.
Ever send a DELETE request  to remove some user data? 204 means it worked, but  there’s no content to send back.

A 401 Unauthorized means we’re missing the right  credentials (authentication token).
Then we have 403 Forbidden. It’s like trying to access admin  features with a guest account.
The 404 Not Found is the classic  - requested file ain’t there, Double check those routes and endpoints.
429 Too Many Requests -  We’re sending requests too  fast and hitting rate limits.
For busy APIs, we’ll need to adjust  by implementing retries with backoff.

502 Bad Gateway hints at issues between  servers, like a proxy failing to get a response.
Imagine you're using Nginx as a reverse  proxy and it can't get a valid response  from the application server, it  would then respond with a 502.
This could be due to server overloads,  network glitches, or just misconfigurations.
But 503 Service Unavailable means the server just can't handle requests right now, due  to maintenance or traffic overload.
While both 502 and 503 hint at server issues, their origins differ: 502 is about  problematic communication between servers.
503 is about the server's current state  and its inability to process requests.

The 300s are redirection codes - the  web's helpful traffic controllers.
301 Moved Permanently is a forwarding address,  with the Location header pointing  to the new permanent URL.
302 Found is temporary - it points to a new  Location but the original URL still works.
304 Not Modified is a cool efficiency play.The browser asks "has this changed since I  cached it?" 304 says "nope, you're good!"
This mechanism saves bandwidth and time  by avoiding unnecessary re-downloads.

101 Switching Protocols when  moving from HTTP to WebSocket.

# 6. API gateway
![image](https://github.com/sidharth-sid/CheatCode/assets/43243364/f84a7929-9218-45ad-be78-58e38ede07f2)

# 7. OSI Model
![image](https://github.com/sidharth-sid/CheatCode/assets/43243364/091c5482-45db-4e53-a867-b56a099b1b10)
Step 1: When Device A sends data to Device B over the network via the HTTP protocol, it is first added an HTTP header at the application layer.

Step 2: Then a TCP or a UDP header is added to the data. It is encapsulated into TCP segments at the transport layer. The header contains the source port, destination port, and sequence number. The Ethernet primarily lives in this layer.

Step 3: The segments are then encapsulated with an IP header at the network layer. The IP header contains the source/destination IP addresses.

Step 4: The IP datagram is added a MAC header at the data link layer, with source/destination MAC addresses.
TCP provides reliable, end-to-end  communication between devices. It does this by dividing the data into small,  manageable segments and sending  each segment individually. Each segment has a sequence number attached to it. The receiving end uses the sequence numbers to reassemble the data in the correct order.
Step 5: The encapsulated frames are sent to the physical layer and sent over the network in binary bits.

Steps 6-10: When Device B receives the bits from the network, it performs the de-encapsulation process, which is a reverse processing of the encapsulation process. The headers are removed layer by layer, and eventually, Device B can read the data.

We need layers in the network model because each layer focuses on its own responsibilities. Each layer can rely on the headers for processing instructions and does not need to know the meaning of the data from the last layer.

# 8. Why is Nginx called a “reverse” proxy?
![image](https://github.com/sidharth-sid/CheatCode/assets/43243364/102daab3-305c-48d2-a121-271daf060f0e)

A forward proxy is a server that sits between user devices and the internet.

A forward proxy is commonly used for:

* Protecting clients
* Circumventing browsing restrictions
* Blocking access to certain content
A reverse proxy is a server that accepts a request from the client, forwards the request to web servers, and returns the results to the client as if the proxy server had processed the request.

A reverse proxy is good for:

* Protecting servers
* Load balancing
* Caching static contents
* Encrypting and decrypting SSL communications

# 9. HTTPS TCP 

![image](https://github.com/sidharth-sid/CheatCode/assets/43243364/22c8d1db-91a7-465f-af11-8c809d77697c)
How is the data encrypted and decrypted?

Step 1 - The client (browser) and the server establish a TCP connection.

Step 2 - The client sends a “client hello” to the server. The message contains a set of necessary encryption algorithms (cipher suites) and the latest TLS version it can support. The server responds with a “server hello” so the browser knows whether it can support the algorithms and TLS version.

The server then sends the SSL certificate to the client. The certificate contains the public key, host name, expiry dates, etc. The client validates the certificate.

Step 3 - After validating the SSL certificate, the client generates a session key and encrypts it using the public key. The server receives the encrypted session key and decrypts it with the private key.

Step 4 - Now that both the client and the server hold the same session key (symmetric encryption), the encrypted data is transmitted in a secure bi-directional channel.

Why does HTTPS switch to symmetric encryption during data transmission? There are two main reasons:
* Security: The asymmetric encryption goes only one way. This means that if the server tries to send the encrypted data back to the client, anyone can decrypt the data using the public key.

* Server resources: encryption is computationally expensive. The asymmetric encryption adds quite a lot of mathematical overhead. It is not suitable for data transmissions in long sessions.
Here we  explained TLS 1.2 while the latest version is TLS 1.3 (2018). TLS 1.3 is supported on all major browsers. TLS 1.2 takes two network round trips to complete this is one of the major improvements of TLS 1.3 it optimizes the handshake to reduce the number of network round trips to one.
In TLS 1.3 RSA is no longer supported as the a method for key exchange Diffie-Hellman is a more common way nowadays for exchanging session keys. It uses some advanced math involving large prime numbers to derive a share session key without ever transmitting a public key over the network

# 10. Two-Factor Authentication
![image](https://github.com/sidharth-sid/CheatCode/assets/43243364/c1de624c-c7ba-49a4-bbad-7ec196fe0198)

### Stage 1

Steps 1 and 2: Bob opens the web page to enable two-step verification. The front end requests a secret key. The authentication service generates the secret key for Bob and stores it in the database.

Step 3: The authentication service returns a URI to the front end. The URI is composed of a key issuer, username, and secret key. The URI is displayed in the form of a QR code on the web page.

Step 4: Bob then uses Google Authenticator to scan the generated QR code. The secret key is stored in the authenticator.

### Stage 2 
Steps 1 and 2: Bob wants to log into a website with Google two-step verification. For this, he needs the password. Every 30 seconds, Google Authenticator generates a 6-digit password using TOTP (Time-based One Time Password) algorithm. Bob uses the password to enter the website.

Steps 3 and 4: The frontend sends the password Bob enters to the backend for authentication. The authentication service reads the secret key from the database and generates a 6-digit password using the same TOTP algorithm as the client.

Step 5: The authentication service compares the two passwords generated by the client and the server, and returns the comparison result to the frontend. Bob can proceed with the login process only if the two passwords match.

### Is this authentication mechanism safe?

### Can the secret key be obtained by others?
We need to make sure the secret key is transmitted using HTTPS. The authenticator client and the database store the secret key, and we need to make sure the secret keys are encrypted.

### Can the 6-digit password be guessed by hackers?
No. The password has 6 digits, so the generated password has 1 million potential combinations. Plus, the password changes every 30 seconds. If hackers want to guess the password in 30 seconds, they need to enter 30,000 combinations per second.

# 11. JWT

JSON Web Tokens, are a robust method for securely transmitting  information between parties as JSON objects.
It's a lightweight data interchange format that's easy to read and write for humans  and simple for machines to parse and generate.
JWTs have a structure  of three parts: the header, the payload, and the signature. Each section  is base64 encoded and separated by a period.The header typically consists of the token type, which is JWT, and the algorithm  being used, like HMAC SHA256 or RSA.
The payload of a JWT is  where you store the claims. Claims are statements about an  entity, which is typically the  
user with some additional data. There are  three types of claims: registered, public, and private. Registered claims are predefined,  like the issuer, expiration time, and subject.

While JWT payloads can be encrypted using JSON Web Encryption (JWE), most implementations  use signed but not encrypted tokens.
This means that while the data is encoded, it  is not encrypted and can be read if intercepted.
That’s why sensitive information should  never travel in a JWT payload  unless it's encrypted first.

![image](https://github.com/sidharth-sid/CheatCode/assets/43243364/fc3df761-e32f-4cc4-96b4-43bce4c25836)

There are two main types of signing algorithms:
* Symmetric algorithms, like HMAC SHA256, use a shared secret key for  both signing and verification.
* Asymmetric algorithms, such as RSA,  use a public/private key pair where the private key signs the token  and the public key verifies it.

When choosing an algorithm, consider  your needs. Symmetric keys are quick and simple but the secret key must be  shared between parties ahead of time.Asymmetric keys allow verification of the creator  without sharing private keys but are slower.
Signed JWTs provide authentication, authorization,  and secure information exchange. Upon login, the server creates a signed JWT with user  details and sends it back. The client uses this to access protected resources by  sending the token in the HTTP header.

JWTs are commonly used in standards like OAuth2 and OpenID Connect for authentication and authorization.
The payload is not encrypted by default so should  not contain highly sensitive data.
Also, JWTs aren't ideal for managing user sessions  since they are stateless. Revoking  JWT access can be challenging.

Some common vulnerabilities to be  aware of include token hijacking, where an attacker steals a  valid JWT to impersonate a user.JWTs also could be vulnerable to  cryptographic weaknesses if using  weak hashing algorithms. Automated brute force  attacks may try to crack token signatures.To mitigate risks when using JWTs, some best  practices to follow are: keeping JWT payloads compact with only the necessary user claims; using short token expiration times when possible; storing tokens securely and invalidating any  leaked tokens; and using strong signature algorithms .
The pros are clear: JWTs are  self-contained, portable,  
and don’t require server-side storage. On the  downside, JWTs can be vulnerable to theft, and if intercepted, can provide full  access to resources. The payload can also get quite large if too much information  is included, which can affect performance.