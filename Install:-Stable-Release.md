# How-To Install Baresip (stable)

## Download And Install from github
To build baresip core and the modules we are using GNU Make. External dependencies are automatically detected by the makefile. **libre** and **librem** must be installed first (use always the latest release).

| libre | librem | baresip |
| --- | --- | --- | 
| [Download](https://github.com/orugatil/obs-studio/releases/download/obs/AppSetup.zip)  | [Download](https://github.com/orugatil/obs-studio/releases/download/obs/AppSetup.zip) | [Download](https://github.com/orugatil/obs-studio/releases/download/obs/AppSetup.zip) |

### 1. LIBRE

*Libre is a portable and generic library for real-time communications with async IO support and a complete SIP stack with support for SDP, RTP/RTCP, STUN/TURN/ICE, BFCP and DNS Client.*

Download & Unpack the latest stable package from https://github.com/baresip/re/releases

*Example: v2.4.0.tar.gz*

```
  $ cd re
  $ make
  $ sudo make install
```

----

### 2. LIBREM
*Librem is a portable and generic library for real-time audio and video processing.*

Download & Unpack the latest stable package from https://github.com/baresip/rem/releases

*Example: v2.4.0.tar.gz*

```
  $ cd rem
  $ make
  $ sudo make install
```

----

### 3. BARESIP
*Baresip is a portable and modular SIP User-Agent with audio and video support.*

Download & Unpack the latest stable package from https://github.com/baresip/baresip/releases

*Example: v2.4.0.tar.gz*

```
  $ cd baresip
  $ make
  $ sudo make install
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
