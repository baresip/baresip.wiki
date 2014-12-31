## h265
H.265 Video Codec

#### Build Module:
Build and Install the required packages:

* x265 from https://github.com/mirror/x265.git
* ffmpeg from git://source.ffmpeg.org/ffmpeg.git
```
   $ ./configure --disable-everything --enable-decoder=hevc \
         && make -j4 && sudo make install
```


#### Build Baresip
```
# make EXTRA_MODULES=h265
# make install

```

#### Enable Module 

To enable the module, add the following line in _˜/.baresip/config_

```
module    h265.so
```

#### Usage

* start baresip with the "vidloop" module, to test a local loop
   from a suitable vidsrc and vidisp module:
```
   $ ./baresip -evv

```



