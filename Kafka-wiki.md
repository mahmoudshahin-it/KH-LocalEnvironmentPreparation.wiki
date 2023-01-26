Welcome to the Kafka wiki!

# Kafka key terminologies

## Kafka overview
Kafka is a distributed streaming platform. It has three main capabilities:
* Reading and writing records like a message queue  
* Storing records with fault tolerance  
* Processing streams as they occur  

Kafka acts like a middleman for data coming into the system (from producers) and out of the system (for consumers or end users).  


## Kafka cluster
A Kafka cluster is a system that consists of several Brokers, Topics, and Partitions.

## Kafka broker
Kafka brokers are stateless. One Kafka broker instance can handle hundreds of thousands of reads and writes per second and each bro-ker can handle TB of messages without performance impact.
Kafka cluster typically consists of multiple brokers to maintain load balance.

## Kafka topic
A Topic is a category/feed name to which records are stored and published.
Producer applications write data to topics and consumer applications read from topics.
Records published to the cluster stay in the cluster until a configurable retention period has passed by.

## Kafka producer
Producers push data to Kafka topics within the broker. The producer can send whatever
message it wants and still have no clue about if anyone is subscribed.  

## Kafka consumer
Consumers pull records off a Kafka topic.  

`Note: Both producer & consumer are completely decoupled.  `

## Zookeeper


## Notes
Kafka retains records in the log, making the consumers responsible for tracking the position in the log, known as the “offset”. Typically, a consumer advances the offset in a linear manner as messages are read.


