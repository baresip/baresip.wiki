The video codecs are implemented using platform APIs or 3rd party libraries.
Some codecs are implemented in software, and some codecs use hardware acceleration
via the GPU.


## Overview


| Video codec | Software           | Hardware                         |
| ----------- | ------------------ | -------------------------------- |
| AV1         | via libaom         | -                                |
| Daala       | libdaala           | -                                |
| H.263       | libavcodec         | -                                |
| H.264       | libx264,libavcodec | libavcodec,v4l2_codec,gstreamer  |
| H.265       | libx265,libavcodec | -                                |
| MPEG4       | libavcodec         | -                                |
| VP8         | libvpx             | -                                |
| VP9         | libvpx             | -                                |


## H.264

Enable hardware codec with avcodec.so module:

```
avcodec_h264enc         h264_videotoolbox
avcodec_h264dec         h264_cuvid
```


## H.265

Enable hardware codec with h265.so module:

```
h265_encoder            hevc_videotoolbox
h265_decoder            hevc_cuvid
```
