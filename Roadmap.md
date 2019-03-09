Wishlist and roadmap for Baresip in random order:

## Audio

## Video

* Add support for libVA video encoding/decoding

## Signaling

* Add support for Websocket-transport for SIP (RFC 7118)
  https://github.com/alfredh/baresip/issues/92

## Various

* Add support for call-logs, CDR (Call Detail Record)

* long term goal: a fully re-entrant libbaresip with no static data




* Private Extensions to the Session Initiation Protocol (SIP) for
  Asserted Identity within Trusted Networks
  https://tools.ietf.org/html/rfc3325

* Locating Session Initiation Protocol (SIP) Servers in a Dual-Stack IP Network
  https://tools.ietf.org/html/rfc7984 

* Add module for AEC (Accoustic Echo Cancellation)

* Congestion control. candidates:
  - https://github.com/EricssonResearch/scream
  - https://tools.ietf.org/html/draft-alvestrand-rtcweb-congestion-03

* Networking: improve IPv4/IPv6 dualstack handling, handle multiple IPv6 addresses.

* Add support for video codec passthrough from vidsrc module to core.
  (For example H.264 codec)

* Add support for Session Timers (RFC 4028)

* Add support for G.729 audio codec (Free License)

* Add support for Reliability of Provisional Responses (RFC 3262)

* ~~Deprecate Speex codec ?
  (The Speex codec has been obsoleted by Opus.)~~

* avformat: add support for audio stream, passed to ausrc API

* Improve packetloss handling for video and/or add support for FEC/retransmission.

* Add SIP message tracing.

* H.264 packetization mode 1

* Add Video Far End Camera Control (FECC) with RFC 4537 and H.281/H.224

* VideoToolbox HEVC encoder and hwaccel

* Add native Android Camera video source module

* Add support for receiving and processing SIP UPDATE requests (RFC 3311)

* Add support for H.263+ video codec

* Add webrtc_aec module (https://github.com/alfredh/baresip-android/issues/24#issuecomment-410344813)

* Add support for attended call transfer.

* Add support for audio/video playout with timestamp syncronization (lip sync)

* Deprecate Silk audio codec? Silk is now inside Opus codec.

* Rewrite audio pipeline ? Move audio-filters closer to ausrc/auplay. This might be needed to get
  AEC working properly.

* Deprecate sdl.so module in favour of sdl2.so ?

* Add support Opus Multistream ? Support for multiple audio channels (> 2).

* Update all audio drivers with all supported sample formats (at least S16 and Float).

* Use timestamps for accurate video playout.

* Deprecate and remove v4l.so module (keep only v4l2.so)

