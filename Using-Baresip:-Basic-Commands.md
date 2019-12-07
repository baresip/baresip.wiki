This page shows how to use the command-line interface of baresip.

```
baresip is ready.
```
<br>

## Basic Call: Outbound

| d .. | 
| --- | 

#### DIAL: 
``d sip:user@domain.com``

```
call: connecting to 'user@domain.com'..
call: SIP Progress: 100 Trying (/)
call: SIP Progress: 101 Connecting (/)
audio: Set audio decoder: PCMA 8000Hz 1ch
audio: Set audio encoder: PCMA 8000Hz 1ch
audio tx pipeline:        alsa ---> vumeter ---> PCMA
audio rx pipeline:        alsa <--- vumeter <--- PCMA
baresip@domain.com: Call established: sip:user@domain.com
```

## Basic Call: Inbound

| D | 
| --- | 
#### ANSWER INCOMING: 
```
sip:baresip@domain.com: Incoming call from:  sip:user@domain.com
```
``D``
```
answering call from sip:user@domain.com with 200
audio: Set audio decoder: PCMA 8000Hz 1ch
audio: Set audio encoder: PCMA 8000Hz 1ch
audio tx pipeline:        alsa ---> vumeter ---> PCMA
audio rx pipeline:        alsa <--- vumeter <--- PCMA
```


## Basic Call: Commands

| 1..9#* | 
| --- | 

##### SEND DTMF:
``1``
```
audio: send DTMF digit: '1'
audio: send DTMF digit end: '1'     
```

----

| m | 
| --- | 

##### MUTE/UNMUTE
``m``
```
call muted
```

----

| x | 
| --- | 

##### HOLD CALL
``x``
```
call: hold sip:user@domain.com
```

----

| X | 
| --- | 
 
##### RESUME CALL
``X``
```
call: resume sip:user@domain.com
```

----

| l | 
| --- | 
 
##### LIST ACTIVE CALL(s):

``l``
```
--- List of active calls (1): ---
  0:00:05  ESTABLISHED  sip:user@domain.com
   
```

----

| c | 
| --- | 
 
##### CALL DEBUG:
``c``

```
===== Call debug (ESTABLISHED) =====
 local_uri:  <sip:baresip@domain.com>
 peer_uri:   <sip:user@domain.com>
 af=AF_INET
SDP session
  local attributes:
    tool='baresip 0.4.11'
  remote attributes:
session media:
audio RTP/AVP
  local formats:
      0 PCMU/8000/1 () *
      8 PCMA/8000/1 () *
    101 telephone-event/8000/1 (0-15) *
  remote formats:
      8 PCMA/8000/1 *
      0 PCMU/8000/1 *
    101 telephone-event/8000/1 (0-16) *
  local attributes:
    label='1'
    rtcp-rsize
    ssrc='1201393216 cname:sip:baresip@domain.com'
    ptime='20'
  remote attributes:
    silenceSupp='off - - - -'
    ptime='20'
```

----

| b | 
| --- | 
  
#### HANGUP: 
``b``

```
call: terminate call '6c90e45c6ae5e786' with sip:user@domain.com
sip:baresip@domain.com: Call with sip:user@domain.com terminated (duration: 20 secs)
```

----

| /uanew | 
| --- | 
  
#### REGISTER UA: 
``/uanew sip:user:password@sip.domain.ext``

```
Creating UA for sip:user:password@sip.domain.ext ...
> sip:user@sip.domain.ext                      zzz 

user@sip.domain.ext: {0/UDP/v4} 200 OK (Some SIP Switch) [1 binding]
All 1 useragent registered successfully! (10520 ms)

```

----

## Basic Call: Help Menu

| h | 
| --- | 
 

| Command | Description | 
| --- | --- | 
 ENTER  | Accept incoming call
 ESC    | Hangup call
 SPACE  | Toggle UAs
 \-      | Send MESSAGE to peer
 /      | Dial from contacts
 =      | Select chat peer
 A      | Stop audio-loop
 C      | List contacts
 D      | Accept incoming call
 M      | Main loop debug
 R      | Create User-Agent
 V      | Stop video-loop
 a      | Start audio-loop
 b      | Hangup call
 c      | Call status
 d      | Dial
 g      | Print configuration
 h      | Help menu
 i      | SIP debug
 l      | List active calls
 m      | Module debug
 n      | Network debug
 q      | Quit
 r      | Registration info
 s      | System info
 t      | Timer debug
 u      | UA debug
 v      | Start video-loop
 y      | Memory status


----

##### ON-CALL HELP MENU: 


| Command | Description | 
| --- | --- | 
ENTER  | Accept incoming call
 ESC    | Hangup call
 SPACE  | Toggle UAs
 \- ..   | Send MESSAGE to peer
 / ..   | Dial from contacts
 = ..   | Select chat peer
 A      | Stop audio-loop
 C      | List contacts
 E      | Cycle video encoder
 I      | Send re-INVITE
 M      | Main loop debug
 R ..   | Create User-Agent
 S      | Statusmode toggle
 V      | Stop video-loop
 X      | Call resume
 a      | Audio stream
 b      | Hangup call
 c      | Call status
 d ..   | Dial
 e      | Cycle audio encoder
 g      | Print configuration
 h      | Help menu
 i      | SIP debug
 l      | List active calls
 m      | Call mute/un-mute
 n      | Network debug
 q      | Quit
 r ..   | Transfer call
 s      | System info
 t      | Timer debug
 u      | UA debug
 v      | Video stream
 x      | Call hold
 y      | Memory status



---

TODO: Add more cases/details
