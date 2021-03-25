# Configuration
## Overview
The configuration is located by default in ~/.baresip. This can be changed by
command line argument -f.
```
baresip -f path_to_your_config
```
In your config directory you find these files:
| File   | Description   |
| - | - |
| config   | Global configuration   |
| accounts | User-Agents that should be created |
| contacts | Contacts (address book) |
| uuid     | Universally Unique Identifier |

## Global configuration
The file config in the configuration directory supports these settings for the
core of baresip. Configuration settings that are module specific can be found
on the wiki pages of the specific modules.

### poll\_method
values: `epoll, kqueue, poll, select`

The polling method used.

default: baresip detects the best polling method available on the system.


### sip\_listen
typical value: `0.0.0.0:5060`

Optionally specify the local IP address and port to listen on incoming SIP
requests. For TLS the port number +1 will be applied.

E.g. to bind to socket 5060 use:
```
sip_listen 0.0.0.0:5060
```

default: Not set. Which means that baresip opens a UDP, a TCP socket and if
with arbitrary port number _p_. Each for the local IPv4 and IPv6 address.
Additionally an IPv4 and an IPv6 socket for TLS are opened on port _p_+1.

### sip\_certificate
typical value: `cert.pem`

TLS certificate used to identify this device.

default: Not set.

### sip\_cafile
typical value: `/etc/ssl/certs/ca-certificates.crt`

TLS trusted certificate file that may contain multiple CA certificates in PEM
format.

default: Not set.

### sip\_trans\_def
values: udp, tcp, tls, ws, wss

The default transport protocol for outgoing peer-to-peer calls. This is used
only if there are multiple local accounts (regint=0) with different transport
protocol.

E.g. If you want to allow for outgoing peer-to-peer calls only TLS, then
specify an account:

```
<sip:foo@localhost;transport=tls>;regint=0
```

Then set `sip_trans_def` to `tls` in order to suppose TLS for each dial
URI without having to specify parameter `transport=tls` for each call.
```
sip_trans_def		tls
```

default: `udp`

### sip\_verify\_server
values: yes, no

Set this to yes if for SIP TLS the peer certificate should be verified.
A value of `no` means that the peer is not verified. Then SIP TLS security is
reduced to only encrypt the SIP packets.

default: `no`

### call\_local\_timeout
values in seconds.

Local timeout for incoming calls.

default: 120

### call\_max\_calls
values: positive integer

Maximum number of calls allowed. Used to reject incoming calls.

default: 4 


### call\_hold\_other\_calls
values: yes, no

Ensures that only one call can be active (established and not put on-hold
locally).

default: yes
