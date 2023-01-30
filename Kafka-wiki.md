
# Kafka key terminologies

## Kafka overview
Kafka is a high-performance distributed streaming platform. It has three main capabilities:
* Reading and writing records like a message queue  
* Storing records with fault tolerance  
* Processing streams as they occur  

Kafka acts like a middleman for data coming into the system (from producers) and out of the system (for consumers or end users).  

Microservices used to talk to each other with APIs like REST, but they can leverage Kafka to communicate between asynchronous services with events. Microservices can use Kafka as the interface for their interactions rather than specific API calls.  


## Kafka cluster
A Kafka cluster is a system that consists of several Brokers, Topics, and Partitions.

## Kafka broker  
Brokers can be thought of as the server side of Kafka.
Kafka brokers are stateless. One Kafka broker instance can handle hundreds of thousands of reads and writes per second and each broker can handle TB of messages without performance impact.
Kafka cluster typically consists of multiple brokers to maintain load balance.  
Each Kafka broker is also called a "bootstrap server".   
Each broker knows about all brokers, topics and partitions.  

## Kafka topic
A topic is a stream of related messages in Kafka.  
A Topic is a category/feed name to which records are stored and published.
Producer applications write data to topics and consumer applications read from topics.
Records published to the cluster stay in the cluster until a configurable retention period has passed by.  
Topics consist of partitions.  
Kafka topics are immutable, once data is written to a partition, it cannot be changed.  
Data in kept only for a limited time (default one week - configurable).  
Order is guaranteed only within a partition (not across partitions.  
Data is assigned randomly to a partition unless key is provided.  
Topics should have replication factors (preferably, 3+). This way if the broker is down, another broker can serve the data.    
A topic is split into multiple partitions.  
All of the records belonging to a particular topic are divided and stored in partitions.  
Kafka distributes the partitions of a particular topic across multiple brokers. 
Kafka also replicates partitions and spreads the replicas across the cluster.  This provides robust fault tolerance; if one broker fails other brokers can take over and pick up where the failed machine left off.

## Kafka producer
Producers push data to Kafka topics within the broker (source of data/message being sent to Kafka). The producer can send whatever
message it wants and still have no clue about if anyone is subscribed.  
Producers can choose to receive acknowledgement of data writes (to get a confirmation from Kafka broker):
* acks=0: Producer won't wait for acknowledgement (possible data loss).
* acks=1: Producer will wait for leader acknowledgement (limited data loss).
* acks=all: Leader + replicas acknowledgement (no data loss). 

## Kafka consumer
Consumers pull records off a Kafka topic.  
Kafka was designed to have multiple consumers. What that means is that one application reading a message from the message broker doesn’t remove it from other applications that might want to consume it as well.  

consumer shall give the topic name and specify one broker to connect to & Kafka will automatically take care of pulling the data from the right broker.  
Data is read in order for each partition.   


Consumer offset: How consumer knows where to read from (Kafka stores offsets not the consumers. the offset commit lives in a Kafka topic named __Consumer_offsets).
* Keeps track of the last message read.
* It has the last offset read by consumer.  
When consumer processes/ read data from Kafka, it should be committing the offsets.  
If a consumer dies, it will be able to read back from where it left off (because of maintaining the consumer offset).  
  All messages behind offset are considered as handled and will not delivered anymore to the particular consumer group.

`Note: Both producer & consumer are completely decoupled.  `

## Kafka consumer group 
A consumer group is a set of consumers which cooperate to consume data from some topics. The partitions of all the topics are divided among the consumers in the group. As new group members arrive and old members leave, the partitions are re-assigned so that each member receives a proportional share of the partitions. This is known as rebalancing the group.  
Each consumer within a group will read from exclusive partition. They cannot read from the same partition.  
Number of consumers in a group shall not exceed number of partitions to avoid having idle consumers.  


## Notes
* Only one broker can be a leader for a given partition.
* Producers can only send data to the broker that is leader of a partition. Kafka producers can only write to leader broker for a partition.
* Consumers by default will read from the leader broker for a partition. They can be configured to read from the closest replica.  
* Each partition has one leader and multiple ISR (in-sync replica).
* In Kafka, the ordering is guaranteed for all messages in one Partition.
  
In order to have the messages/events in the same partition, it is required to assign a special key to the message. Kafka distributes them according to key hash: hashCode(key) % N; where N — is a count of partitions.
This means if we assign the same key for all events like ORDER_CREATE, ORDER_MODIFY, and ORDER_CANCEL, all of them will be sent to one partition and all of them will be sent in the same order.   


## Zookeeper  
Helps maintaining the Kafka cluster.  
It is a distributed store that provides discovery, configuration, and synchronisation services in highly available way.  
Zookeeper does the following:
* Manages brokers (keeps a list of them).
* Failover detection & recovery.  
* Performs leader election for partitions.
* Store Access Control List (ACL) & secrets.
Kafka 2.x cannot work without Zookeeper.  
  
   
Recent versions 3.x can work without Zookeeper. Zookeeper replaced with Kafka Raft (KRaft). Details to be added later.  
Kafka 4.x won't have Zookeeper anymore.


## Notes
Kafka retains records in the log, making the consumers responsible for tracking the position in the log, known as the “offset”. Typically, a consumer advances the offset in a linear manner as messages are read.


