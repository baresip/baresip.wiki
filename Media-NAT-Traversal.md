Modules implementing NAT Traversal for RTP/RTCP media:

| Module  | Protocol                                     | Transport | Note           |
| ------- | -------------------------------------------- | --------- | -------------- |
| stun    | Session Traversal Utilities for NAT (STUN)   | UDP       |                |
| turn    | Traversal Using Relays around NAT (TURN)     | UDP       |                |
| ice     | Interactive Connectivity Establishment (ICE) | UDP       | Uses STUN/TURN |
| pcp     | Port Control Protocol (PCP)                  | UDP       |                |
| natpmp  | NAT Port Mapping Protocol (NAT-PMP)          | UDP       |                |

