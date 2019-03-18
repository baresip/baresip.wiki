Wishlist and roadmap for Baresip in random order:

## Audio

* Add support for G.729 audio codec (Free License)

* Add support Opus Multistream ? Support for multiple audio channels (> 2).

* Update all audio drivers with all supported sample formats (at least S16 and Float).


## Video

* Add support for video codec passthrough from vidsrc module to core.
  (For example H.264 codec)

* H.264 packetization mode 1

* Add Video Far End Camera Control (FECC) with RFC 4537 and H.281/H.224

* ~~VideoToolbox HEVC encoder and hwaccel~~

* Add native Android Camera video source module

* Add support for H.263+ video codec

* ~~Deprecate sdl.so module in favour of sdl2.so ?~~

* ~~Deprecate and remove v4l.so module (keep only v4l2.so)~~

* Use timestamps for accurate video playout.


## Media

* avformat: add support for audio stream, passed to ausrc API

* Add support for audio/video playout with timestamp syncronization (lip sync)

* Deprecate old gstreamer (gst) audio/video modules ?


## Media transport

* Congestion control. candidates:
  - https://github.com/EricssonResearch/scream
  - https://tools.ietf.org/html/draft-alvestrand-rtcweb-congestion-03

* Improve packetloss handling for video and/or add support for FEC/retransmission.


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

* long term goal: a fully re-entrant libbaresip with no static data

* Networking: improve IPv4/IPv6 dualstack handling, handle multiple IPv6 addresses.



test

