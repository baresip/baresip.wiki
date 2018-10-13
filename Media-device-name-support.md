## Media device name support

The baresip API supports setting and getting a list of device names,
for audio drivers and video drivers. Some modules implement this API.


## Audio sources

| audio driver | Supported |
| ------------ | --- | 
| alsa         | -   |
| aubridge     | -   |
| audiounit    | -   |
| aufile       | n/a |
| coreaudio    | -   |
| gst          | n/a |
| gst1         | n/a |
| jack         | -   |
| opensles     | -   |
| oss          | -   |
| portaudio    | -   |
| pulse        | Yes |
| rst          | n/a |
| sndio        | -   |
| winwave      | Yes |


## Video sources

| video driver | Supported |
| ------------ | --- | 
| avcapture    | Yes |
| avformat     | -   |
| cairo        | n/a |
| dshow        | Yes |
| fakevideo    | -   |
| qtcapture    | -   |
| rst          | -   |
| v4l          | -   |
| v4l2         | Yes |
| v4l2_codec   | -   |
| vidbridge    | n/a |
| x11grab      | n/a |

