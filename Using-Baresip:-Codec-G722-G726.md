## G722 / G726
G722 Audio Codec

#### Build Module:
Build and Install the required packages:

_Debian_
```console
$ apt-get install libspandsp-dev
```

_CentOS_
```console
$ yum install libspandsp-devel
```

_Mac_
using [HomeBrew](https://brew.sh/)
```console 
$ brew install spandsp
```

#### Build Baresip
Module G722 will be compiled by default when spandsplib is available

```
$ make
  CC [M]  build-arm6/modules/g722/g722.o
  LD [M]  g722.so
  CC [M]  build-arm6/modules/g726/g726.o
  LD [M]  g726.so
  CC [M]  build-arm6/modules/plc/plc.o
  LD [M]  plc.so

$ make install

```

#### Enable Module 

The G722 module is enabled by default in _˜/.baresip/config_

```
module    g722.so
```

#### Usage

Codec will be automatically used. Order the codecs according to your desired SDP priority preferences in  _˜/.baresip/config_


