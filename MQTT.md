Maintained by : [Suryansh Agarwal](https://github.com/Suryansh470)
# MQTT (Message Queuing Telemetry Transport)
MQTT (MQ Telemetry Transport or Message Queuing Telemetry Transport) is an ISO standard publish-subscribe-based messaging protocol (lightweight). It works on top of the TCP/IP protocol. It is designed for connections with remote locations where a "small code footprint" is required or the network bandwidth is limited. The publish-subscribe messaging pattern requires a message broker.

There are various libraries based on different programming languages
* wolfMQTT (C based)
* M2Mqtt (C# based)
* Adafruit IO (Ruby on Rails, Node.js based)
and much more

## Advantages
- MQTT is a publish-subscribe messaging protocol that also was developed for resource-constrained devices. 
- When a device or service publishes data to a topic, all of the devices subscribed will automatically get the updated information.

## Disadvantages
- MQTT uses TCP connections to a MQTT broker.  
- Having an always-on connection will limit the time the devices can be put to sleep.
 
**NOTE :** This can be somewhat mitigated by using MQTT-S, which works with UDP instead of TCP. 
- MQTT also lacks encryption since the protocol was intended to be lightweight and encryption would add significant overhead.

