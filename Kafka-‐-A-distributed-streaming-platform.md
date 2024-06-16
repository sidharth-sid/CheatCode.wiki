What is an “A distributed streaming platform”? First, we need to define what is a stream. For that, I have a definition that made me really understand it: Streams are just infinite data, data that never end. It just keeping arriving, and you can process it in real-time.
And distributed? Distributed means that Kafka works in a cluster, each node in the cluster is called Broker. Those brokers are just servers executing a copy of apache Kafka.
So, basically, Kafka is a set of machines working together to be able to handle and process real-time infinite data.

## Kafka Architecture
https://miro.medium.com/v2/resize:fit:720/format:webp/1*NKTKq2z6NC058p3hjIBGBA.png
As you can see it is very similar to what we’ve discussed about messaging, but here we don’t have the Queue concept, instead, we have the concept of Topics.

The Topic is a very specific type of data stream, it’s very similar to a Queue, it receives and delivers messages as well, but there are some concepts that we need to understand about topics.

Apache Kafka is a distributed streaming platform that operates as a publish-subscribe messaging system, designed to handle high-throughput, low-latency data streams. Here’s an overview of Kafka’s architecture:

Key Components
Brokers:

* Kafka runs as a cluster on one or more servers called brokers.
* Each broker is identified by an integer ID and is responsible for maintaining a portion of the log’s partitions.
* Brokers receive messages from producers, store them on disk, and serve them to consumers.
Topics:

* A topic is a category or feed name to which records are published.
* Topics are split into partitions, and each partition is an ordered, immutable sequence of records.
Partitions:

* Each topic is divided into multiple partitions to allow parallel processing.
* Partitions are the fundamental unit of scalability in Kafka.
* Each partition is replicated across multiple brokers for fault tolerance.
Producers:

* Producers publish data to topics.
* They send records to a specific topic and can control which partition within the topic the record is sent to.
Consumers:

* Consumers subscribe to one or more topics and process the feed of records.
* Consumers belong to consumer groups, and each record is delivered to one consumer within the group.
Consumer Groups:

* Consumers are grouped together into consumer groups for scalability and fault tolerance.
* Each partition in a topic is assigned to exactly one consumer within the same consumer group, allowing for load balancing.
ZooKeeper:

* Kafka uses Apache ZooKeeper for distributed coordination.
* ZooKeeper manages and coordinates the Kafka brokers, maintains metadata about topics, partitions, and brokers, and handles leader election.

Detailed Architecture
1. Broker Cluster
* Kafka brokers form a cluster, where each broker is responsible for a subset of partitions in the cluster.
* Brokers communicate with each other to ensure high availability and durability of messages through replication.
* If a broker fails, the partitions it hosts are reassigned to other brokers.
2. Partitions and Replication
* Each partition in a topic has one leader and zero or more followers.
* The leader handles all read and write requests for the partition, while followers replicate the data.
* If the leader fails, one of the followers is automatically promoted to be the new leader.
* Replication ensures data durability and availability in case of broker failures.
3. Producers and Message Delivery
* Producers send data to Kafka topics.
* They can distribute messages to partitions based on a key, which ensures all messages with the same key are sent to the same partition.
* Producers can also use custom partitioning logic or rely on round-robin distribution.
4. Consumers and Consumer Groups
* Consumers read data from Kafka topics.
* Each consumer in a group processes records from one or more partitions, ensuring that no two consumers in the same group process the same partition.
* Kafka maintains the offset of each consumer group for each partition, which tracks the last consumed record.
* Consumers can re-read records by resetting offsets.
5. ZooKeeper Coordination
* ZooKeeper keeps track of the status of Kafka brokers, topics, and partitions.
* It manages metadata and coordinates leader elections for partitions.
* ZooKeeper ensures that the cluster configuration is consistent across all brokers.
* Data Flow in Kafka
Producer to Broker:

* Producers send records to a Kafka broker.
* The broker appends the records to the appropriate partition log.
Replication:

* The leader broker for the partition replicates the records to follower brokers.
* Followers confirm receipt, ensuring the records are durable.
Broker to Consumer:

* Consumers pull records from the leader broker of the partition.
* The consumer’s offset is updated in ZooKeeper to keep track of the consumed records.

### Comparison

![image](https://github.com/sidharth-sid/CheatCode/assets/43243364/8591b267-ce0d-439f-89ff-df3e4a72a793)

In Kafka, the number of partitions is not strictly limited by the number of brokers in the cluster. However, the number of brokers does impact the efficiency and distribution of partitions. Here’s a detailed explanation:

Key Considerations
## Distribution of Partitions:

* Kafka distributes partitions across brokers to balance the load and ensure fault tolerance.
* Each broker will host some partitions, and partitions are replicated to provide redundancy.
## Replication Factor:

* The replication factor determines how many copies of each partition exist across the brokers.
* For example, with a replication factor of 3 in a 3-broker cluster, each partition would be replicated on all three brokers.
* The replication factor should not exceed the number of brokers.
## Practical Limits
## Number of Partitions:

* Technically, Kafka does not impose a hard limit on the number of partitions.
* The practical limit depends on factors like broker memory, CPU, network capacity, and storage.
* More partitions can improve parallelism but also increase overhead.
## Distribution and Replication:

* Partitions should be evenly distributed across brokers.
* With 3 brokers, having a number of partitions that is a multiple of 3 helps achieve an even distribution.
## Examples
Example with a Replication Factor of 1:

* If you have 3 brokers and set the replication factor to 1 (no redundancy), you can have as many partitions as your brokers can handle in terms of resource capacity.
E.g., 100 partitions can be evenly distributed as ~33 partitions per broker.
Example with a Replication Factor of 3:

* With a replication factor of 3, each partition will be replicated on all three brokers.
If you have 100 partitions, each broker will store the entire set of partitions (100 each) to maintain the replication factor.
Optimal Configuration
## Balanced Load:

* For optimal performance, ensure the number of partitions is a multiple of the number of brokers.
E.g., with 3 brokers, consider having 3, 6, 9, 12, etc., partitions to keep the load balanced.
Fault Tolerance:

* A replication factor of 2 or 3 is common for fault tolerance.
With a replication factor of 3 and 3 brokers, each partition will have a leader and two replicas, ensuring high availability.
Practical Scenario
Imagine you have a Kafka cluster with 3 brokers:

* Replication Factor: 3 (each partition is replicated across all brokers)
Number of Partitions: 9
Each partition is distributed across the brokers, with one broker being the leader for the partition and the other two acting as replicas. This configuration ensures balanced load and high availability.

In summary, the number of partitions in a Kafka cluster with 3 brokers can be any number, but for optimal performance and load balancing, it should be a multiple of the number of brokers. The replication factor also plays a crucial role in determining how partitions are distributed and replicated across the brokers.
