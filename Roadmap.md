Wishlist and roadmap for Baresip in random order:


* Add support for libVA video encoding/decoding

* Add a more flexible management interface, for issuing commands from a shell
  or a network node.

* Add support for Websocket-transport for SIP (RFC 7118)
  https://github.com/alfredh/baresip/issues/92

* Add support for call-logs, CDR (Call Detail Record)

* ~~A Real-time Transport Protocol (RTP) Header Extension for
  Client-to-Mixer Audio Level Indication
  https://tools.ietf.org/html/rfc6464~~

* long term goal: a fully re-entrant libbaresip with no static data

* Add support for video timestamps in vidsrc and vidcodec API

* Private Extensions to the Session Initiation Protocol (SIP) for
  Asserted Identity within Trusted Networks
  https://tools.ietf.org/html/rfc3325

* Locating Session Initiation Protocol (SIP) Servers in a Dual-Stack IP Network
  https://tools.ietf.org/html/rfc7984 

* Add module for AEC (Accoustic Echo Cancellation)

* Congestion control. candidates:
  - https://github.com/EricssonResearch/scream
  - https://tools.ietf.org/html/draft-alvestrand-rtcweb-congestion-03

* ~~Loading and unloading modules via long commands.~~

* Networking: improve IPv4/IPv6 dualstack handling, handle multiple IPv6 addresses.
