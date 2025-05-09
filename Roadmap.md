Wishlist and roadmap for Baresip in random order.
You are welcome to add entries, please add your name next to it [My name]

## Video

* vidmix: add a video mixing module based on rem/vidmix (@sreimers)
* avcodec: add support for Android mediacodec HW accelleration https://github.com/baresip/baresip/issues/2240
* avformat: add support for VAAPI hw accelleration https://github.com/baresip/baresip/issues/2241


## Audio

* aaudio: https://developer.android.com/ndk/guides/audio/aaudio/aaudio
* Start audio source only if SDP negotiation results in sending of audio
* Optimization of audio TX thread for low latency and stability against underruns
* mpa: drop usage of speex resampler, use core/auresamp instead [alfredh]
* webrtc_aec: merge two modules into one and upgrade api. (alfredh)
* telephone-events and multiple clockrates (https://github.com/baresip/baresip/issues/2062)
* ~~Merge pulse.so and pulse_async.so modules~~
* Make it possible to dynamically turn sndfile filter on/off
* Deprecate mpa module (alfredh)
* amr: add support for `mode-set` parameter


## Media transport

* Improve packetloss handling for video and/or add support for FEC/retransmission (RFC 4588)

* Add support for loss-tolerant RTP payload for ISO MPEG-1/2 Layer III Audio "MPA-ROBUST" (RFC 5219)
https://tech.ebu.ch/docs/tech/tech3326.pdf
https://www.rfc-editor.org/rfc/rfc5219.txt

* Add support for SCTP in addition to UDP, TCP and TLS.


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
