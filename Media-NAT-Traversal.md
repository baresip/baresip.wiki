Modules implementing NAT Traversal for RTP/RTCP media:

| Module  | Protocol                                     | Transport | Note           |
| ------- | -------------------------------------------- | --------- | -------------- |
| stun    | Session Traversal Utilities for NAT (STUN)   | UDP       |                |
| turn    | Traversal Using Relays around NAT (TURN)     | UDP       |                |
| ice     | Interactive Connectivity Establishment (ICE) | UDP       | Uses STUN/TURN |
| natpmp  | NAT Port Mapping Protocol (NAT-PMP)          | UDP       |                |
| pcp     | Port Control Protocol (PCP)                  | UDP       |                |


## Example accounts

```
<sip:user@example.com>;medianat=stun;stunserver="stun:stun.l.google.com:19302"
<sip:user@example.com>;medianat=turn;stunserver="stun:my.turn.server";stunuser=USER;stunpass=SECRET
<sip:user@example.com>;medianat=ice;stunserver="stun:stun.l.google.com:19302"
<sip:user@example.com>;medianat=natpmp
<sip:user@example.com>;medianat=pcp
```

