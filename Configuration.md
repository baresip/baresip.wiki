# Configuration
## Overview
The configuration is located by default in ~/.baresip. This can be changed by
command line argument -f.
```
baresip -f path_to_your_config
```
In your config directory you find these files:
| File   | Description   |
| - | - |
| config   | Global configuration   |
| accounts | User-Agents that should be created |
| contacts | Contacts (address book) |
| uuid     | Universally Unique Identifier |

## Global configuration
The file config in the configuration directory supports these settings for the
core of baresip. Configuration settings that are module specific can be found
on the wiki pages of the specific modules.

### `poll_method`
values: `epoll, kqueue, poll, select`

The polling method used.

default: baresip detects the best polling method available on the system.


### `sip_listen`
typical value: `0.0.0.0:5060`

Optionally specify the local IP address and port to listen on incoming SIP
requests. For TLS the port number +1 will be applied. If not set baresip opens
a UDP, a TCP socket with arbitrary port number _p_. Each for the local IPv4 and
IPv6 address. Additionally an IPv4 and an IPv6 socket for TLS are opened onport
_p_+1.

E.g. to bind to socket 5060 use:
```
sip_listen 0.0.0.0:5060
```

This opens UDP and TCP sockets on port 5060 for IPv4 and IPv6 on the local IP
address of the network interface specified with `net_interface`. And this opens
also two TCP socket for TLS on port 5061, one for IPv4 and one for IPv6.

default: not set.

### `sip_certificate`
typical value: `cert.pem`

TLS certificate used to identify this device.

default: not set.

### `sip_cafile`
typical value: `/etc/ssl/certs/ca-certificates.crt`

TLS trusted certificate file that may contain multiple CA certificates in PEM
format.

default: not set.

### `sip_trans_def`
values: `udp, tcp, tls, ws, wss`

The default transport protocol for outgoing peer-to-peer calls. This is used
only if there are multiple local accounts (regint=0) with different transport
protocol.

E.g. If you want to allow for outgoing peer-to-peer calls only TLS, then
specify an account:

```
<sip:foo@localhost;transport=tls>;regint=0
```

Then set `sip_trans_def` to `tls` in order to suppose TLS for each dial
URI without having to specify parameter `transport=tls` for each call.
```
sip_trans_def		tls
```

default: `udp`

### `sip_verify_server`
values: `yes, no`

Set this to yes if for SIP TLS the peer certificate should be verified.
A value of `no` means that the peer is not verified. Then SIP TLS security is
reduced to only encrypt the SIP packets.

default: `no`

### `call_local_timeout`
values in seconds.

Local timeout for incoming calls.

default: 120

### `call_max_calls`
values: positive integer

Maximum number of calls allowed. Used to reject incoming calls.

default: 4 


### `call_hold_other_calls`
values: `yes, no`

Ensures that only one call can be active (established and not put on-hold
locally).

default: `yes`

### `audio_path`

The path where the audio files for the ring, ringback and error tones are
located.

default: `/usr/local/share/baresip`

### `audio_player`
value: `<module>,<device>`

The baresip module and the speaker device used for audio playback of incoming
speech and the ring, ringback and error tones.

default: `alsa,default`

### `audio_source`
value: `<module>,<device>`

The baresip module and the microphone device used for audio recording of the
local speech.

default: `alsa,default`

### `audio_alert`
value: `<module>,<device>`

The baresip module and the speaker device used for audio playback of the signal
tone for an incoming SIP text message.

default: `alsa,default`

### `ausrc_srate`

typical values: `16000, 32000, 48000, ...`

Optionally bind the audio sample rate for the microphone recording to a
specified value. If not set, the sample rate is chosen to fit the codecs sample
rate. Thus no re-sampling has to be done.

default: not set

### `auplay_srate`

typical values: `16000, 32000, 48000, ...`

Optionally bind the audio sample rate for the microphone recording to a
specified value. If not set, the sample rate is chosen to fit the codecs sample
rate. Thus no re-sampling has to be done.

default: not set

### `ausrc_channels`
typical values: `0, 1, 2`

Optionally set the number of channels of the microphone. A value of zero means
that the channel number is chosen to fit the codecs channel number. Thus no
re-sampling has to be done.

default: `0`

### `auplay_channels`
typical values: `0, 1, 2`

Optionally set the number of channels of the speaker device. A value of zero
means that the channel number is chosen to fit the codecs channel number. Thus
no re-sampling has to be done.

default: `0`

### `audio_txmode`
values: `poll, thread`

default: `poll`

### `audio_level`
values: no

default: `no`

### `ausrc_format`
values: `s16, float, s24_3le`

Sample format of the microphone device.

default: `s16`

### `auplay_format`
values: `s16, float, s24_3le`

Sample format of the speaker device.

default: `s16`

### `auenc_format`
values: `s16, float, s24_3le`

Sample format of the audio encoder.

default: `s16`

### `audec_format`
values: `s16, float, s24_3le`

Sample format of the audio decoder.

default: `s16`

### `audio_buffer`
values: `<min>-<max>`

Optionally change the default audio buffer for the remote speech located before
the speaker device. Note: See also setting `jitter_buffer_delay`!

default: 20-160		# ms

### `video_source`
value: `<module>,<device>`
typical value: `v4l2,/dev/video0`

The camera module and device used for SIP video calls.

default: not set

### `video_display`
value: `<module>,<device>`
typical value: `v4l2,/dev/video0`

The video display module and device used for SIP video calls.

default: not set

### `video_size`
value: `<width>,<height>`

The camera and encoding resolution. Is also used for video decoding and depends
on the decoder how it is used.

default: `640,480`

