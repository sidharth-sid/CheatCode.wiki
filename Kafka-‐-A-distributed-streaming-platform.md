What is an “A distributed streaming platform”? First, we need to define what is a stream. For that, I have a definition that made me really understand it: Streams are just infinite data, data that never end. It just keeping arriving, and you can process it in real-time.
And distributed? Distributed means that Kafka works in a cluster, each node in the cluster is called Broker. Those brokers are just servers executing a copy of apache Kafka.
So, basically, Kafka is a set of machines working together to be able to handle and process real-time infinite data.

## Kafka Architecture
https://miro.medium.com/v2/resize:fit:720/format:webp/1*NKTKq2z6NC058p3hjIBGBA.png
As you can see it is very similar to what we’ve discussed about messaging, but here we don’t have the Queue concept, instead, we have the concept of Topics.

The Topic is a very specific type of data stream, it’s very similar to a Queue, it receives and delivers messages as well, but there are some concepts that we need to understand about topics.
```
<html>
<body>
<!--StartFragment--><h3>Comparison</h3>
Feature/Aspect | Kafka | AWS SQS
-- | -- | --
Type | Distributed streaming platform | Managed message queuing service
Architecture | Clustered with brokers and partitions | Managed service, single queue per service
Message Model | Publish-Subscribe with topics and partitions | FIFO and standard queues
Message Persistence | Durable storage with configurable retention | Short-term storage (default 4 days, up to 14 days)
Throughput | High, suitable for millions of messages per second | Moderate, varies based on use case
Scalability | Highly scalable with partitions and consumer groups | Automatically scales with usage
Latency | Low-latency | Slightly higher latency compared to Kafka
Integration | Integration with various data systems and stream processors (e.g., Kafka Streams, Flink) | Seamless integration with AWS ecosystem
Management Overhead | Requires management of clusters and brokers | Fully managed, minimal operational overhead
Cost | Depends on infrastructure and operational costs | Pay-as-you-go pricing, based on usage
Message Replayability | Yes, with offsets | No, once a message is processed, it's gone
Use Cases | Real-time analytics, event sourcing, log aggregation | Decoupling microservices, background tasks, buffering

<h3></h3><!--EndFragment-->
</body>
</html>
```