Acoustic Echo Cancellation (AEC) is supported via different methods.
AEC is useful for speaker-phone configurations.

## audiounit module (iOS)

This module is an audio driver for iOS which is using the
Hardware AEC block found in all iPhones. This has been tested
with very high quality. (ref. VoiceProcessingIO)


## pulse module

The pulse module is an audio driver using the Linux Pulseaudio
subsystem. The pulseaudio backend can be configured to enable AEC.
Ref: https://github.com/alfredh/baresip/wiki/Using-PulseAudio:-module-echo-cancel

## speex_aec module

This module is using the libspeex AEC. Unfortunately it is not
working properly, and will most likely be deprecated at any time.


## webrtc_aec module

The module has a portable software AEC using the WebRTC SDK. The module
is implementing the baresip `aufilt` API. It should work on
different platforms such as Android, OSX and Linux.