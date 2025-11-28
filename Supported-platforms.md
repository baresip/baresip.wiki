
----

#### Supported platforms

| Platform/OS:     | Package:                                     |  Maintainer: |
| ---------------- | -------------------------------------------- | ------------ |
| Android          | https://github.com/juha-h/baresip-studio     | Juha         |
| Arch Linux       | https://aur.archlinux.org/packages/baresip/  | [Dmitrij D. Czarkoff](http://github.com/czarkoff) |
| CentOS Stream 9  | `dnf install epel-release`, then `dnf install baresip`  | [Robert Scheck](https://github.com/robert-scheck)  |
| CentOS Stream 10 | `dnf install epel-release`, then `dnf install baresip`  | [Robert Scheck](https://github.com/robert-scheck)  |
| Debian 11.0 (Bullseye)| https://packages.debian.org/bullseye/baresip    | Debian VoIP team |
| Debian 12.0 (Bookworm)| https://packages.debian.org/bookworm/baresip    | Debian VoIP team |
| Fedora 41        | `dnf install baresip`                        | [Robert Scheck](https://github.com/robert-scheck)  |
| Fedora 42        | `dnf install baresip`                        | [Robert Scheck](https://github.com/robert-scheck)  |
| Fedora Rawhide   | `dnf install baresip`                        | [Robert Scheck](https://github.com/robert-scheck)  |
| FreeBSD 10.1     | http://www.freshports.org/audio/baresip/     |              |
| iOS              | https://github.com/baresip/baresip-ios       |              |
| Mac OS X         | `brew install baresip` or `port install baresip` |              |
| mingw-w64          | https://github.com/baresip/baresip-win32     | [sreimers](https://github.com/sreimers) |
| OpenBSD 5.7      | http://ports.su/telephony/baresip/baresip    | [Dmitrij D. Czarkoff](http://github.com/czarkoff) |
| OpenWRT          |  https://github.com/openwrt/telephony        | Jiri Slachta |
| RHEL 8           | `dnf install epel-release`, then `dnf install baresip`  | [Robert Scheck](https://github.com/robert-scheck)  |
| RHEL 9           | `dnf install epel-release`, then `dnf install baresip`  | [Robert Scheck](https://github.com/robert-scheck)  |
| RHEL 10           | `dnf install epel-release`, then `dnf install baresip`  | [Robert Scheck](https://github.com/robert-scheck)  |
| Raspberry Pi OS  |                                              | [Andrew Webster](https://github.com/webstean)     |
| Rocky Linux 8    | `dnf install epel-release`, then `dnf install baresip`  | [Robert Scheck](https://github.com/robert-scheck)  |
| Rocky Linux 9    | `dnf install epel-release`, then `dnf install baresip`  | [Robert Scheck](https://github.com/robert-scheck)  |
| Rocky Linux 10    | `dnf install epel-release`, then `dnf install baresip`  | [Robert Scheck](https://github.com/robert-scheck)  |
| Ubuntu 18.04 (Bionic) | https://packages.ubuntu.com/bionic/baresip |                  |
| Ubuntu 20.04 (Focal)  | https://packages.ubuntu.com/focal/baresip  |                  |
----

Not Supported: Cygwin,SymbianOS,Solaris


### Supported platforms:

* Android 8 (API level 26) or later
* Apple MacOS 11 and later (Xcode 10 or later)
* Apple iOS (10.0 or later)
* Linux (kernel 4.0 or later, and glibc 2.31 or later)
* Windows 10 or better


### Supported compilers:

- gcc 9.x
- gcc 10.x
- gcc 11.x (e.g. Ubuntu 22.04)
- gcc 12.x (e.g. Debian 12)
- gcc 13.x (e.g. Ubuntu 24.04)
- gcc 14.x (e.g. Debian 13)
- gcc 15.x
- clang 9
- clang 10 (e.g. Ubuntu 20.04)
- clang 11 (e.g. Debian 11)
- clang 12
- clang 13
- clang 14 (e.g. Debian 12)
- clang 15
- clang 16
- clang 17
- clang 18 (e.g. Ubuntu 24.04)
- clang 19 (e.g. Debian 13)
- clang 20
- VS2022


### Supported versions of OpenSSL:

- OpenSSL version 1.0.1 (Not supported)
- OpenSSL version 1.0.2 (Not supported)
- OpenSSL version 1.1.0 (Not supported)
- OpenSSL version 1.1.1 (Not supported)
- OpenSSL version 3.0.x
- OpenSSL version 3.1.x
- OpenSSL version 3.2.x
- OpenSSL version 3.3.x
- OpenSSL version 3.4.x
- OpenSSL version 3.5.x
- LibreSSL version 2.x
- LibreSSL version 3.x
- BoringSSL is not supported


### Supported version of FFmpeg:

FFmpeg 4.4.5 "Rao" or later

```
libavutil      56. 70.100
libavcodec     58.134.100
libavformat    58. 76.100
libavdevice    58. 13.100
libavfilter     7.110.100
libswscale      5.  9.100
libswresample   3.  9.100
libpostproc    55.  9.100
```

### Supported versions of CMake:

CMake version 3.18...4.0

