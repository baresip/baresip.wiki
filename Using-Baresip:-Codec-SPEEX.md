## SPEEX
SPEEX Audio Codec

#### Build Module:
Build and Install the required packages:

* DEBIAN: libspeex-dev
```
   # apt-get install libspeex-dev
```


#### Build Baresip
Module SPEEX will be compiled by default when libspeex-dev is available

```
# make
  CC [M]  build-arm6/modules/speex/speex.o
  LD [M]  speex.so

# make install

```

#### Enable Module 

The SPEEX module can be enabled in _˜/.baresip/config_

```
module    speex.so
```

#### Usage

Codec will be automatically used. Order the codecs according to your desired SDP priority preferences in  _˜/.baresip/config_
