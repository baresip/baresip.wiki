## The Opus audio codec

#### Build Module:
Build and Install the required packages:

_DEBIAN_
```console 
$ apt-get install libopus-dev
```

_Mac_
Using [HomeBrew](https://brew.sh/)
```console 
$ brew install opus
```

#### Build Baresip
Module Opus will be compiled by default when libopus is available

```
$ make
  CC [M]  build-x86_64/modules/opus/decode.o
  CC [M]  build-x86_64/modules/opus/encode.o
  CC [M]  build-x86_64/modules/opus/opus.o
  CC [M]  build-x86_64/modules/opus/sdp.o
  LD [M]  opus.so

$ make install

```

#### Enable Module 

The Opus module is enabled by default in _˜/.baresip/config_

```
module     opus.so
```