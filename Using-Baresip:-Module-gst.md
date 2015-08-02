## GST
The module 'gst' is using the Gstreamer framework to play external media and provide this as an internal audio source.

### Build Module:
Install the required packages:

```
gstreamer0.10-alsa
gstreamer0.10-doc
gstreamer0.10-ffmpeg
gstreamer0.10-plugins-bad
gstreamer0.10-plugins-base
gstreamer0.10-plugins-good
gstreamer0.10-plugins-ugly
gstreamer0.10-tools
gstreamer0.10-x
libgstreamer-plugins-base0.10-0
libgstreamer-plugins-base0.10-dev
libgstreamer0.10-0
libgstreamer0.10-dev
```

#### Compile Baresip
```
# make && make install
  CC [M]  build-x86_64/modules/gst/gst.o
  CC [M]  build-x86_64/modules/gst/dump.o
  LD [M]  gst.so

...
```

#### Enable Module 

To enable the module, uncomment the following line in _˜/.baresip/config_

```
module			gst.so
```

### Usage

Configure a local _(file://)_ or remote _(http://, etc)_ playbin source in _˜/.baresip/config_ #Audio section replacing the default settings:
``` 
...

# Audio
audio_player            alsa,default
audio_source            gst,file:///path/to/music.mp3
audio_alert             alsa,default

...

```