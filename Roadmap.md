Wishlist and roadmap for Baresip in random order:

## Audio

* Add support for G.729 audio codec (Free License)

* ~~Add support for MPA Layer III encoding (libmp3lame ?)~~
https://github.com/alfredh/baresip/issues/699

* Add support for MPEG-4 AAC Low Complexity Profile and AAC-LD
https://tech.ebu.ch/docs/tech/tech3326.pdf

* ~~Assign UA-accounts to specific audio devices~~
https://github.com/alfredh/baresip/issues/683

* Dynamically adjust sending ptime to fit RTP packets
  into max_payload_size (a bit less than MTU).


## Video

* Use timestamps for accurate video playout.

* Add Video Far End Camera Control (FECC) with RFC 4537 and H.281/H.224

* Add native Android Camera video source module

* Add support for H.263+ video codec

* ~~Merge avcodec.so and h265.so modules into one module~~

* Video recording using video filter with hardware encoding

## Media

* Add support for audio/video playout with timestamp syncronization (lip sync)


## Media transport

* Congestion control. candidates:
  - https://github.com/EricssonResearch/scream
  - https://tools.ietf.org/html/draft-alvestrand-rtcweb-congestion-03
  - https://tools.ietf.org/html/draft-ietf-rmcat-nada-13

* Improve packetloss handling for video and/or add support for FEC/retransmission.

* Add support for loss-tolerant RTP payload for ISO MPEG-1/2 Layer III Audio "MPA-ROBUST" (RFC 5219)
https://tech.ebu.ch/docs/tech/tech3326.pdf
https://www.rfc-editor.org/rfc/rfc5219.txt

* Add support for tunneling of RTP/UDP over TURN over TCP/TLS.
  (UDP transport from TURN Server to Peer).


## Signaling

* Add support for Websocket-transport for SIP (RFC 7118)
  https://github.com/alfredh/baresip/issues/92

* Private Extensions to the Session Initiation Protocol (SIP) for
  Asserted Identity within Trusted Networks
  https://tools.ietf.org/html/rfc3325

* Locating Session Initiation Protocol (SIP) Servers in a Dual-Stack IP Network
  https://tools.ietf.org/html/rfc7984 

* Add support for Session Timers (RFC 4028)

* Add support for Reliability of Provisional Responses (RFC 3262)

* Add support for receiving and processing SIP UPDATE requests (RFC 3311)

* Add support for attended call transfer.

* Add SIP message tracing.



## Various

* Add support for call-logs, CDR (Call Detail Record)

* Networking: improve IPv4/IPv6 dualstack handling, handle multiple IPv6 addresses.

* Support mosquitto (MQTT) protocol over TLS

* Intercom/paging support 

  (https://tools.ietf.org/html/rfc5373 (?))
  
  auto answer call, when:
  - "Call-Info: <sip:xxx.xxx.xxx.xxx>;answer-after=0" SIP header is added.
  - ";intercom=true" is added to the INVITE

  See: https://freeswitch.org/confluence/display/FREESWITCH/Intercom
  

## WebRTC Protocols

* Bundle (https://tools.ietf.org/html/draft-ietf-mmusic-sdp-bundle-negotiation-54)