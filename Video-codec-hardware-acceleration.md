The video codecs are implemented using platform APIs or 3rd party libraries.
Some codecs are implemented in software, and some codecs use hardware acceleration
via the GPU.


## Overview


| Video codec | Software           | Hardware                         |
| ----------- | ------------------ | -------------------------------- |
| AV1         | via libaom         | -                                |
| Daala       | libdaala           |                                  |
| H.263       | libavcodec         |                                  |
| H.264       | libx264,libavcodec | libavcodec,v4l2_codec,gstreamer  |
| H.265       | libx265,libavcodec | -                                |
| MPEG4       | libavcodec         |                                  |
| VP8         | libvpx             |                                  |
| VP9         | libvpx             |                                  |
