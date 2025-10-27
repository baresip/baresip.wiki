Wishlist and roadmap for Baresip in random order.
You are welcome to add entries, please add your name next to it [My name]

## Video

* vidmix: add a video mixing module based on rem/vidmix (@sreimers)
* avcodec: add support for Android mediacodec HW accelleration https://github.com/baresip/baresip/issues/2240


## Audio

* Start audio source only if SDP negotiation results in sending of audio
* Optimization of audio TX thread for low latency and stability against underruns
* telephone-events and multiple clockrates (https://github.com/baresip/baresip/issues/2062)
* Make it possible to dynamically turn sndfile filter on/off
* amr: add support for `mode-set` parameter
* Deprecate G.726 audio codec


## Media transport

* Improve packetloss handling for video and/or add support for FEC/retransmission (RFC 4588)


## Signaling

* Add support for WebSocket outbound URI ws[s]://www.example.com:[port][/path]

* Private Extensions to the Session Initiation Protocol (SIP) for
  Asserted Identity within Trusted Networks
  https://tools.ietf.org/html/rfc3325

* Add support for Session Timers (RFC 4028)

* dynamic_menu: Wait for hold acknowledgement before initiating transfer
  https://github.com/baresip/baresip/issues/2083

* Add support for SIP forking (fixes for 100rel if a SIP call is forked by a SIP proxy)
  https://github.com/baresip/baresip/issues/2114#issuecomment-1247672363

* Feature-Request: Show Cancel reason in menu #3363


## CLI

* WIN32 parsing args (getopt fallback) https://github.com/baresip/baresip/issues/1820#issue-1218229212


## Misc

* gtk: Add Wayland backend
* ci: Get rid of Chocolatey for installing OpenSSL, use alternative like source or Conan or image pre-installed
