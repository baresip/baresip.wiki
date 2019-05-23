## GST1
The module 'gst1' is using the Gstreamer framework to play external media and provide this as an internal audio source.

### Build Module:
Install the required packages:

```
sudo apt-get install gstreamer1.0-alsa gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-tools gstreamer1.0-x libgstreamer-plugins-base1.0-0 libgstreamer-plugins-base1.0-dev libgstreamer1.0-0 libgstreamer1.0-dev
```

#### Compile Baresip
```
# make && make install
  CC [M]  build-x86_64/modules/gst1/gst.o
  LD [M]  gst1.so

...
```

#### Enable Module 

To enable the module, uncomment the following line in _˜/.baresip/config_

```
module			gst1.so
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