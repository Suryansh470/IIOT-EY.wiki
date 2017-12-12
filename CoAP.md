Maintained by : [Suryansh Agarwal](https://github.com/Suryansh470)
# CoAP (Constrained Application Protocol)
Constrained Application Protocol (CoAP) is a specialized Internet Application Protocol for constrained devices, as defined in RFC 7228. It enables those constrained devices called "nodes" to communicate with the wider Internet using similar protocols. 

CoAP is a service layer protocol (lightweight) that is intended for use in resource-constrained internet devices, such as wireless sensor network nodes. CoAP is designed to easily translate to HTTP for simplified integration with the web, while also meeting specialized requirements such as multicast support, very low overhead, and simplicity.

CoAP can run on most devices that support UDP or a UDP analogue.

There are various libraries to implement CoAP based on different programming languages :
* CoAPthon (Python based)
* libcoap (C based)
* nCoap (Java based)
and much more

**It has many features :** 
- Overhead and parsing complexity.
- URI and content-type support.
- Support for the discovery of resources provided by known CoAP services.
- Simple subscription for a resource, and resulting push notifications.
- Simple caching based on max-age.

## Advantages
- It uses minimal resources, so it is a good option for low-power sensors. 
- Since it uses UDP, it also can run on top of packet-based technologies such as SMS, and messages can be marked confirmable or nonconfirmable to work with QoS. 
- Datagram Transport Layer Security (DTLS) can be used for encryption.

## Disadvantages
- It is a one-to-one protocol, so broadcast capabilities are not native to the protocol.

**NOTE :** This is eliminated in MQTT but then it doesn't have so many advantages and features.



