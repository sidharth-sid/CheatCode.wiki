# 1. API Protocols
[ByteByteGo](https://github.com/ByteByteGoHq/system-design-101?tab=readme-ov-file#rest-api-vs-graphql)

![image](https://github.com/sidharth-sid/CheatCode/assets/43243364/127daa40-0c22-463d-bacc-6888c5f13ab9)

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
Features: 
 - build on HTTP 2
 - modern high performance protocol for comms b/w services
 - define protocol buffers to define service methods and msg formats
 - low latency , high throughput, support for multiple languages 
-  good choice for distributed systems in data centers
## 6.  MQTT
## 7.  SSE
## 8.  AMQP
## 9.  EDI
## 10. EDA
## 11. WEBSOCKETS
Features:
- persistent load bi-directional connection between client and server to facilitate real-time data transfer this makes websocket ideal for applications
where instant updates are critical, such as chat applications online gaming and trading platforms

# 2. REST API vs. GraphQL
- REST
The downside is it may require multiple roundtrips to assemble related data from separate endpoints.

- GraphQL
Provides a single endpoint for clients to query for precisely the data they need.
Clients specify the exact fields required in nested queries, and the server returns optimized payloads containing just those fields.
Supports Mutations for modifying data and Subscriptions for real-time notifications.
Great for aggregating data from multiple sources and works well with rapidly evolving frontend requirements.
However, it shifts complexity to the client side and can allow abusive queries if not properly safeguarded
Caching strategies can be more complicated than REST.
The best choice between REST and GraphQL depends on the specific requirements of the application and development team. GraphQL is a good fit for complex or frequently changing frontend needs, while REST suits applications where simple and consistent contracts are preferred.
