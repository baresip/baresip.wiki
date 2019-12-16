Wishlist and roadmap for Baresip in random order.
You are welcome to add entries, please add your name next to it [My name]


## Audio

* Add support for G.729 audio codec (Free License)

* Add support for MPEG-4 AAC "mpeg4-generic" / "aac-hbr" (RFC 3640)
  https://tech.ebu.ch/docs/tech/tech3326.pdf

* Support MPA Layer II **and** Layer III **and** optional MPEG-2 AAC ADTS as "Layer 4"

* ~~Add support for apt-X and Enhanced apt-X (RFC 7310) by libavcodec or libopenaptx~~

* Enhance audio pipeline to support sample-rate conversion, add modules
  using external resamplers (e.g. libresample)


## Video

* Add native Android Camera video source module.
  (perhaps it already works with ffmpeg libavformat)

* Video recording using video filter with hardware encoding

* ~~Configurable text overlay video filter on the video stream to display caller-id, date/time, video stats etc
  (should be implemented in vidinfo.so)~~


## Media

* Add support for audio/video playout with timestamp synchronization (lip sync)

* Always try to mirror the dynamic RX fmtp settings for TX encoding (and fmtp signalisation) as callee
and only read the settings from local config when calling another party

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

* Add a module that supports RTP Multicast paging from Algo, CyberData and Polycom devices (sometimes called Multicast Slaves)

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

* Implement audio priority for the audio_player so that a page/intercom can be heard during an active call (for example).
  

## WebRTC Protocols

* Bundle (https://tools.ietf.org/html/draft-ietf-mmusic-sdp-bundle-negotiation-54)