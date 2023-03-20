# How-To Install Baresip (GIT)

## Download And Install from GIT
To build baresip core and the modules we are using GNU Make. External dependencies are automatically detected by the makefile. **libre** and **librem** must be installed first. 

| libre | baresip |
| --- | --- | 
| [About](https://github.com/baresip/re) | [About](https://github.com/baresip/baresip) |
| [Download](https://github.com/baresip/re/archive/master.zip)  | [Download](https://github.com/baresip/baresip/archive/master.zip) |

*Note: GIT version of baresip should work with the latest dev versions of libre+librem*

### 1. LIBRE

*Libre is a portable and generic library for real-time communications with async IO support and a complete SIP stack with support for SDP, RTP/RTCP, STUN/TURN/ICE, BFCP and DNS Client.*

Clone the latest GIT version:
```
  $ git clone https://github.com/baresip/re
```

```
$ cmake -B build
$ cmake --build build -j
$ sudo cmake --install build
$ sudo ldconfig
```

----

### 3. BARESIP (git)
*Baresip is a portable and modular SIP User-Agent with audio and video support.*

Clone the latest GIT version:
```
  $ git clone https://github.com/baresip/baresip
```

Compile and Install from source:
```
$ cmake -B build
$ cmake --build build -j
$ cmake --install build
```

### Update ldconfig cache
```
$ sudo ldconfig
```
On some distributions, /usr/local/lib may not be included in ld.so.conf.
You can check with 
```bash
$ grep "/usr/local/lib" /etc/ld.so.conf.d/*.conf
```
and add if necessary:
```bash
$ echo "/usr/local/lib" | sudo tee /etc/ld.so.conf.d/libc.conf
$ sudo ldconfig
```

## Configure Baresip
Default templates for configuration files will be created on first execution in: 
```
$HOME/.baresip 
```

You can now edit the files *"config"* and *"accounts"* to customize your installation. 

Sample configurations:

* [accounts](https://github.com/baresip/baresip/blob/master/docs/examples/accounts)
* [config](https://github.com/baresip/baresip/blob/master/docs/examples/config)
* [contacts](https://github.com/baresip/baresip/blob/master/docs/examples/contacts)
