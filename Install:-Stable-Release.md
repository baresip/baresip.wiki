# How-To Install Baresip (stable)

## Download And Install from github
To build baresip core and the modules we are using CMake. External dependencies are automatically detected. **libre** must installed first (use always the latest release).

| libre | baresip |
| --- | --- | 
| [Download](https://github.com/baresip/re/releases) | [Download](https://github.com/baresip/baresip/releases) |

## Example Requirements

### Debian/Ubuntu

```bash
apt install make cmake pkg-config git clang ca-certificates libopus-dev libasound2-dev libmosquitto-dev libspandsp-dev libpulse-dev libssl-dev libz-dev
```

### 1. LIBRE

*Libre is a portable and generic library for real-time communications with async IO support and a complete SIP stack with support for SDP, RTP/RTCP, STUN/TURN/ICE, BFCP and DNS Client.*

Download & Unpack the latest stable package from https://github.com/baresip/re/releases

*Example: v3.0.0.tar.gz*

```
$ cmake -B build -DCMAKE_BUILD_TYPE=Release 
$ cmake --build build -j
$ sudo cmake --install build
$ sudo ldconfig
```

----

### 3. BARESIP
*Baresip is a portable and modular SIP User-Agent with audio and video support.*

Download & Unpack the latest stable package from https://github.com/baresip/baresip/releases

*Example: v3.0.0.tar.gz*

```
$ cmake -B build -DCMAKE_BUILD_TYPE=Release 
$ cmake --build build -j
$ cmake --install build
```

### Update ldconfig cache
```
$ sudo ldconfig
```
On some distributions, /usr/local/lib may not be included in ld.so.conf.
You can check with `grep "/usr/local/lib" /etc/ld.so.conf.d/*.conf`
and add if necessary:
```
$ echo "/usr/local/lib" | sudo tee /etc/ld.so.conf.d/libc.conf
$ sudo ldconfig
```


## Configure Baresip
Default templates for configuration files will be created on first execution in: 
```
$HOME/.baresip 
```

You can now edit the files *"config"* and *"accounts"* to customize your installation. 

* Sample configurations:

  - [accounts](https://github.com/baresip/baresip/blob/master/docs/examples/accounts)
  - [config](https://github.com/baresip/baresip/blob/master/docs/examples/config)
  - [contacts](https://github.com/baresip/baresip/blob/master/docs/examples/contacts)


## Generate Debian Package

```bash
cmake -B build && cmake --build build -j 
cd build && cpack -G DEB
```
