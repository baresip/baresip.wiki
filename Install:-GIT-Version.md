# How-To Install Baresip (GIT)

## Download And Install from GIT
To build baresip core and the modules we are using GNU Make. External dependencies are automatically detected by the makefile. **libre** and **librem** must be installed first. 

| libre | librem | baresip |
| --- | --- | --- | 
| [About](https://github.com/baresip/re) | [About](https://github.com/baresip/rem) | [About](https://github.com/baresip/baresip) |
| [Download](https://github.com/baresip/re/archive/master.zip)  | [Download](https://github.com/baresip/rem/archive/master.zip) | [Download](https://github.com/baresip/baresip/archive/master.zip) |

*Note: GIT version of baresip should work with the latest dev versions of libre+librem*

### 1. LIBRE

*Libre is a portable and generic library for real-time communications with async IO support and a complete SIP stack with support for SDP, RTP/RTCP, STUN/TURN/ICE, BFCP and DNS Client.*

Clone the latest GIT version:
```
  $ git clone https://github.com/baresip/re
```

```
  $ cd re
  $ make
  $ sudo make install
```

----

### 2. LIBREM
*Librem is a portable and generic library for real-time audio and video processing.*

Clone the latest GIT version:
```
  $ git clone https://github.com/baresip/rem
```

```
  $ cd rem
  $ make
  $ sudo make install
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
  $ cd baresip
  $ make
  $ sudo make install
```

Disable TLS:
```
  $ cd baresip
  $ make USE_TLS= USE_OPENSSL=
  $ sudo make USE_TLS= USE_OPENSSL= install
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

Sample configurations:

* [accounts](https://github.com/alfredh/baresip/blob/master/docs/examples/accounts)
* [config](https://github.com/alfredh/baresip/blob/master/docs/examples/config)
* [contacts](https://github.com/alfredh/baresip/blob/master/docs/examples/contacts)


## Static Build

```
git clone https://github.com/baresip/re
git clone https://github.com/baresip/rem
git clone https://github.com/baresip/baresip
make -C re libre.a
make -C rem librem.a
make -C baresip baresip STATIC=1
```

Global Makefile example
```makefile
MAKE += -j4

baresip: Makefile librem.a libre.a
        @rm -f baresip/baresip baresip/src/static.c
        $(MAKE) baresip -C baresip STATIC=1 \
                LIBRE_SO=$(PWD)/re LIBREM_PATH=$(PWD)/rem

libre.a: Makefile
        @rm -f re/libre.*
        $(MAKE) $@ -C re

librem.a: Makefile libre.a
        @rm -f rem/librem.*
        $(MAKE) $@ -C rem

.PHONY: clean
clean:
        $(MAKE) distclean -C baresip
        $(MAKE) distclean -C rem
        $(MAKE) distclean -C re

.PHONY: info
info:
        $(MAKE) -C baresip bareinfo
```