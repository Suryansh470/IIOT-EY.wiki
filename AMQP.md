Maintained By : [Suryansh Agarwal](https://github.com/Suryansh470)
# AMQP (Advanced Message Queuing Protocol)
The Advanced Message Queuing Protocol (AMQP) is an open standard application layer protocol for message-oriented middleware. The defining features of AMQP are message orientation, queuing, routing (including point-to-point and publish-and-subscribe), reliability and security.

AMQP mandates the behaviour of the messaging provider and client to the extent that implementations from different vendors are interoperable, in the same way as SMTP, HTTP, FTP, etc. have created interoperable systems.

Unlike JMS, which defines an API and a set of behaviors that a messaging implementation must provide, AMQP is a wire-level protocol. A wire-level protocol is a description of the format of the data that is sent across the network as a stream of bytes. 

It can be implemented in various ways : 
#### AMQP 1.0 broker implementations
- **Apache Qpid**, an open-source project at the Apache Foundation
- **Apache ActiveMQ**, an open-source project at the Apache Foundation

## Disadvantages
- The latest AMQP 1.0 version of the spec is not backward compatible with the older (and more popularly deployed and used ) versions of the spec.
- This is not as simple as just HTTP 1.0 to HTTP 1.1 or other wire protocol version differences. Some community members consider the new and old protocols to be essentially entirely different protocols and are choosing to only support one or the other.
