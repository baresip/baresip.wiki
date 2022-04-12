# Multicast module usage:
The module/multicast is an easy to use tool to send and receive RTP streams without the need of SIP and SDP. The main use-case are announcements. This means the multicast module sends an RTP stream to a multicast IP address. On the other side there are multiple listeners that binds to this multicast address and play the announcement simultaneously. Users are able to start an arbitrary number of outgoing RTP streams. To receive streams, the module implements a receiver including a priority logic, since mixing multiple incoming streams makes no sense. The multicast receiver logic holds up to 255 different listeners configured via the baresip commands defined later on this page or the baresip config file. A listener is configured by IP address, port number and a positive priority value. This tuple has to be unique. The listener with the priority 1 is the most important. An incoming RTP stream with priority 1 will stop all other multicast listeners. The section **Call priority** describes the interaction with incoming, outgoing and established calls.

## Information command:
* `/mcinfo`: Shows all multicast relevant information

## Sender commands:
* `/mcsend addr=<IPv4|IPv6>:<PORT> codec=<AUCODEC>`: Start a multicast sender&source to send on the specified address and audio codec
* `/mcstop addr=<IPv4|IPv6>:<PORT>`: Stop and destroy the stream on the given address
* `/mcstopall`: Stop and destroy all outgoing streams at once
* `/mcsenden enable=<1|0>`: Enable / Disable all multicast sender without removing them from the sender list

## Receiver commands:
* `/mcreg addr=<IPv4|IPv6>:<PORT> prio=<PRIORITY NUMBER>`: Enable a multicast receiver&player for the specified address and priority
* `/mcunreg addr=<IPv4|IPv6>:<PORT>`: Remove and destroy a multicast receiver specified by the address
* `/mcunregall`: Remove and destroy all multicast receiver at once
* `/mcchprio addr=<IPv4|IPv6>:<PORT> prio=<NEW PRIORITY NUMBER>`: Change the priority of **addr** to **prio**. A hot swap of the current playing multicast is possible. 
* `/mcprioen prio=<PRIORITY NUMBER>`: Enable / Disable all multicast receiver with priority <= **prio** without removing them from the receiver list
* `/mcprioren range=<0-255> enable=<0|1>`: Enable / Disable all multicast receiver in a specified priority range
* `/mcignore prio=<0-255>`: Ignore an active stream on given priority until a new stream is received.
* `/mcmute prio=<0-255>`: Toggle the mute state of a given priority until a new stream is received. A muted stream does not effect the priority handling.
* `/mcregen enable=<1|0>`: Enable / Disable all multicast receiver without removing them from the receiver list

## Receiver config via baresip config file:
From time to time it is useful to configure a predefined list of multicast receivers. In such cases, a user writes these receivers into the baresip config file in the following form:
* multicast_listener <IPv4|IPv6>:\<PORT\>
* multicast_listener -
* multicast_listener -
* multicast_listener <IPv4|IPv6>:\<PORT\>

The line numbers are directly connected to its priorities. In the example above, one configured the two receivers with priority **1** and **4** while **2** and **3** are empty. A user may configure the empty priorities later on with the command `/mcreg` or change some priorities.

## Call priority:
With the call priority, a user can define multicast streams which does have a higher priority than a call. It is enabled by adding the following line in the baresip config file.
* multicast_call_prio <0-255>

To ensure the highest priority for a call, just remove the config parameter or assign the value 0.
If a stream is running with higher priority than a call, the module prevent all incoming calls by returning the SIP code 480. In the same time the module prevents the user to initiate outgoing calls. Call which are already established are set onhold until the high priority stream is done. The call is resumed automatically.

## Multicast TTL (Time-To-Live)
Sending on a multicast IP class address will have a IP TTL value of 1. The standard value of 1 limits the packages to the local network. A device behind a router is therefore not able to get the packages. The reason is the router decrements the TTL of the package and if the TTL reaches 0 the router drops the package. A user can change the value of the TTL field with the following line in the baresip config file.
* multicast_ttl <0-255>

This allows the user to configure the range of the multicast packages. Assigning the value 0 or 1 or removing the config line completely will result in the standard TTL value of 1.

## Multicast jitter buffer
The multicast receiver and player uses the baresip/libre provided configurable jitter buffer. For the configuration, the following two lines are used:
* multicast_jbuf_type <JBUF_OFF, JBUF_FIXED, JBUF_ADAPTIVE>
* multicast_jbuf_delay <1 - upper bound>

The delay configuration uses the number of RTP packages.

## Supported Audio codecs:
* PCMU (codec module G711)
* PCMA (codec module G711)
* G722 (codec module G722)