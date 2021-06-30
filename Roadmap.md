Wishlist and roadmap for Baresip in random order.
You are welcome to add entries, please add your name next to it [My name]


## Audio

* audiounit: upgrade to latest iOS AVAudioSession API


## Video

* Save send/receive video-stream using video filter (hardware encoding?)
  Can .y4m file be used as container?


## Media

* Add support for audio/video playout with timestamp synchronization (lip sync)


## Media transport

* Improve packetloss handling for video and/or add support for FEC/retransmission.

* Add support for tunneling of RTP/UDP over TURN over TCP/TLS.
  (UDP transport from TURN Server to Peer).

* Add support for loss-tolerant RTP payload for ISO MPEG-1/2 Layer III Audio "MPA-ROBUST" (RFC 5219)
https://tech.ebu.ch/docs/tech/tech3326.pdf
https://www.rfc-editor.org/rfc/rfc5219.txt

* Add support for SCTP in addition to UDP, TCP and TLS.


## Signaling

* Private Extensions to the Session Initiation Protocol (SIP) for
  Asserted Identity within Trusted Networks
  https://tools.ietf.org/html/rfc3325

* Locating Session Initiation Protocol (SIP) Servers in a Dual-Stack IP Network
  https://tools.ietf.org/html/rfc7984 

* Add support for Session Timers (RFC 4028)

* Add support for Reliability of Provisional Responses (RFC 3262)

* Add support for receiving and processing SIP UPDATE requests (RFC 3311)

* Add support for SIP Replaces header (RFC 3891)

* Add support for attended call transfer

* Add support for SIP outbound reg-id (RFC 5626)


## Applications

* Add support for audio conference [Ralf Weinbrecher / https://github.com/rwbr] [PR](https://github.com/baresip/baresip/pull/1411)


## Security

* SIP/TLS Verify server certificate.
  https://tools.ietf.org/html/rfc5922


## Network

* Networking: improve IPv4/IPv6 dualstack handling, handle multiple IPv6 addresses.

* Add support for SIP stack multi-homing (listen on all IP addresses and in outgoing requests
  choose source IP address based on OS route to destination address)


## Various

* libre: A lot of small SIP speakers don't enforce even UDP port number for RTP, so should baresip?

* webrtc_aec: upgrade to the latest WebRTC SDK API (use webrtc::AudioProcessing api)
  investigate usage of webrtc-audio-processing package
  (needs help and support from the community)

* Add examples for the different control interfaces and outputs, for easier choice of web/tcp/event/CLI parsing. (Matthias Šubik)


## WebRTC Protocols

* Bundle (https://tools.ietf.org/html/rfc8843)

* Congestion control. https://tools.ietf.org/html/draft-ietf-rmcat-gcc-02
