## Video Drivers

This table shows the various Video driver modules and which
pixel formats they support. New pixel formats can be added
at any time. Modules in alphabetical order.

| video source   | YUV420P | YUV444P | YUYV422 | UYVY422 | NV12 | NV21 | ARGB | RGB32 | RGB565 | RGB555 | NOTE |
| -------------- | ------- | ------- | ------- | ------- | ---- | ---- | ---- | ----- | ------ | ------ | ---- |
| avcapture      | YUV420P | -       | YUYV422 | UYVY422 | NV12 | -    | ARGB | -     | -      | -      |
| avformat       | YUV420P | YUV444P | -       | -       | NV12 | NV21 | -    | -     | -      | -      |
| cairo          | -       | -       | -       | -       | -    | -    | -    | RGB32 | -      | -      |
| dshow          | -       | -       | -       | -       | -    | -    | -    | RGB32 | -      | -      |
| fakevideo      | YUV420P | -       | -       | -       | -    | -    | -    | -     | -      | -      |
| qtcapture      | YUV420P | -       | YUYV422 | UYVY422 | -    | -    | ARGB | -     | -      | -      |
| rst            | YUV420P | -       | -       | -       | -    | -    | -    | -     | -      | -      |
| v4l2           | YUV420P | -       | YUYV422 | UYVY422 | NV12 | NV21 | -    | RGB32 | RGB565 | RGB555 |
| v4l2_codec     | -       | -       | -       | -       | -    | -    | -    | -     | -      | -      | Opaque |
| vidbridge      | -       | -       | -       | -       | -    | -    | -    | -     | -      | -      | Opaque |
| x11grab        | -       | -       | -       | -       | -    | -    | -    | RGB32 | RGB565 | RGB555 |


## Video Display modules

| video display  | YUV420P | YUV444P | YUYV422 | UYVY422 | NV12 | NV21 | ARGB | RGB32 | RGB565 | RGB555 | NOTE |
| -------------- | ------- | ------- | ------- | ------- | ---- | ---- | ---- | ----- | ------ | ------ | ---- |
| directfb       | YUV420P | -       | -       | -       | -    | -    | -    | -     | -      | -      |
| fakevideo      | -       | -       | -       | -       | -    | -    | -    | -     | -      | -      | Any
| omx            | YUV420P | -       | -       | -       | -    | -    | -    | -     | -      | -      |
| opengl         | YUV420P | -       | -       | -       | -    | -    | -    | RGB32 | -      | -      |
| opengles       | -       | -       | -       | -       | -    | -    | -    | -     | RGB565 | -      |
| sdl2           | YUV420P | -       | -       | -       | NV12 | -    | -    | RGB32 | -      | -      |
| vidbridge      | -       | -       | -       | -       | -    | -    | -    | -     | -      | -      | Opaque |
| x11grab        | -       | -       | -       | -       | -    | -    | -    | RGB32 | RGB565 | RGB555 |



## Video Codec modules

| video codec    | YUV420P | YUV444P | YUYV422 | UYVY422 | NV12 | NV21 | ARGB | RGB32 | RGB565 | RGB555 | NOTE |
| -------------- | ------- | ------- | ------- | ------- | ---- | ---- | ---- | ----- | ------ | ------ | ---- |
| av1            | YUV420P | -       | -       | -       | -    | -    | -    | -     | -      | -      |
| avcodec        | YUV420P | YUV444P | -       | -       | NV12 | NV21 | -    | -     | -      | -      |
| gst_video      | YUV420P | -       | -       | -       | -    | -    | -    | -     | -      | -      |
| gst_video1     | YUV420P | -       | -       | -       | -    | -    | -    | -     | -      | -      |
| h265           | YUV420P | YUV444P | -       | -       | NV12 | NV21 | -    | -     | -      | -      |
| v4l2_codec     | -       | -       | -       | -       | -    | -    | -    | -     | -      | -      | Opaque |
| vp8            | YUV420P | -       | -       | -       | -    | -    | -    | -     | -      | -      |
| vp9            | YUV420P | -       | -       | -       | -    | -    | -    | -     | -      | -      |


## Video Filter modules

| video filter   | YUV420P | YUV444P | YUYV422 | UYVY422 | NV12 | NV21 | ARGB | RGB32 | RGB565 | RGB555 | NOTE |
| -------------- | ------- | ------- | ------- | ------- | ---- | ---- | ---- | ----- | ------ | ------ | ---- |
| avfilter       | YUV420P | YUV444P | -       | -       | NV12 | NV21 | -    | -     | -      | -      |
| selfview       | YUV420P | -       | -       | -       | -    | -    | -    | -     | -      | -      |
| snapshot       | -       | -       | -       | -       | -    | -    | -    | -     | -      | -      | Any
| swscale        | YUV420P | YUV444P | -       | -       | NV12 | NV21 | -    | -     | -      | -      |
| vidinfo        | -       | -       | -       | -       | -    | -    | -    | -     | -      | -      | Any
