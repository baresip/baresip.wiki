Wishlist and roadmap for Baresip in random order.
You are welcome to add entries, please add your name next to it [My name]


## Audio

* Add support for G.729 audio codec (Free License)

* Enhance audio pipeline to support sample-rate conversion, add modules
  using external resamplers (e.g. libresample)

* audiounit: upgrade to latest iOS AVAudioSession API

* webrtc_aec: upgrade to the latest WebRTC SDK API


## Video

* Video recording using video filter with hardware encoding

* Add video codec (enum vidcodec_id) to vidsrc API. Enable video passthrough in avformat.so
  Merge v4l2.so and v4l2_codec.so modules.

* sdl: Preserve aspect ratio in video display (fullscreen mode)


## Media

* Add support for audio/video playout with timestamp synchronization (lip sync)

* Always try to mirror the dynamic RX fmtp settings for TX encoding (and fmtp signalisation) as callee
and only read the settings from local config when calling another party


## Media transport

* Congestion control. candidates:
  - https://tools.ietf.org/html/draft-ietf-rmcat-gcc-02 (Preferred)
  - https://tools.ietf.org/html/draft-ietf-rmcat-nada-13
  - https://github.com/EricssonResearch/scream

* Improve packetloss handling for video and/or add support for FEC/retransmission.

* Add support for loss-tolerant RTP payload for ISO MPEG-1/2 Layer III Audio "MPA-ROBUST" (RFC 5219)
https://tech.ebu.ch/docs/tech/tech3326.pdf
https://www.rfc-editor.org/rfc/rfc5219.txt

* Add support for tunneling of RTP/UDP over TURN over TCP/TLS.
  (UDP transport from TURN Server to Peer).

* Add a module that supports RTP Multicast paging from Algo, CyberData and Polycom devices (sometimes called Multicast Slaves)

* Add support for SCTP in addition to UDP, TCP and TLS.

## Signaling

* ~~Add support for Websocket-transport for SIP (RFC 7118)
  https://github.com/alfredh/baresip/issues/92~~

* Private Extensions to the Session Initiation Protocol (SIP) for
  Asserted Identity within Trusted Networks
  https://tools.ietf.org/html/rfc3325

* Locating Session Initiation Protocol (SIP) Servers in a Dual-Stack IP Network
  https://tools.ietf.org/html/rfc7984 

* Add support for Session Timers (RFC 4028)

* Add support for Reliability of Provisional Responses (RFC 3262)

* Add support for receiving and processing SIP UPDATE requests (RFC 3311)

* Add support for SIP Replaces header (RFC 3891)

* Add support for attended call transfer.

* Add support for conference [Ralf Weinbrecher / https://github.com/rwbr]

* Add examples for the different control interfaces and outputs, for easier choice of web/tcp/event/CLI parsing. (Matthias Šubik)

## Security

* Add support for SIP over TLS SNI (Server Name Indication)

* SIP/TLS Verify server certificate.
  https://tools.ietf.org/html/rfc5922


## Various

* Add support for call-logs, CDR (Call Detail Record)

* Networking: improve IPv4/IPv6 dualstack handling, handle multiple IPv6 addresses.

* Add support for SIP stack multi-homing (listen on all IP addresses and in outgoing requests
  choose source IP address based on OS route to destination address)

* ~~Support mosquitto (MQTT) protocol over TLS~~

* Intercom/paging/MOH support 

  (https://tools.ietf.org/html/rfc5373 (?))
  
  auto answer call, when:
  - "Call-Info: <sip:xxx.xxx.xxx.xxx>;answer-after=0" SIP header is added.
  - ";intercom=true" is added to the INVITE

  See: https://freeswitch.org/confluence/display/FREESWITCH/Intercom
  See: https://tools.ietf.org/html/rfc5359 - Session Initiation Protocol Service Examples

* Implement audio priority for the audio_player so that a page/intercom can be heard during an active call (for example).

* Add a command to (un)register UA [jose1711]

* Deprecate or remove RFC 5168 XML Schema for Media Control
* add support for sending DTMF tones for A B C D


## WebRTC Protocols

* Bundle (https://tools.ietf.org/html/draft-ietf-mmusic-sdp-bundle-negotiation-54)