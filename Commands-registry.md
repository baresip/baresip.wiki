The interactive console supports long and short commands. Long commands
are prefixed with slash `/`. Short commands are single ASCII characters.

## Long commands

/about                       About box
/accept                      Accept incoming call
/answermode                  Set answer mode
/apistate                    User Agent state
/auloop                      Start audio-loop <srate ch>
/auloop_stop                 Stop audio-loop
/auplay                      Switch audio player
/ausrc                       Switch audio source
/callstat                    Call status
/conf_reload                 Reload config file
/config                      Print configuration
/contact_next                Set next contact
/contact_prev                Set previous contact
/contacts                    List contacts
/dial ..                     Dial
/dialcontact                 Dial current contact
/hangup                      Hangup call
/help                        Help menu
/insmod                      Load module
/listcalls                   List active calls
/loglevel                    Log level toggle
/main                        Main loop debug
/memstat                     Memory status
/message                     Message current contact
/modules                     Module debug
/netstat                     Network debug
/options                     Options
/play                        Play audio file
/quit                        Quit
/reginfo                     Registration info
/rmmod                       Unload module
/sipstat                     SIP debug
/sysinfo                     System info
/timers                      Timer debug
/uadel                       Delete User-Agent
/uafind                      Find User-Agent <aor>
/uanew                       Create User-Agent
/uanext                      Toggle UAs
/uastat                      UA debug
/uuid                        Print UUID
/vidloop                     Start video-loop <codec>
/vidloop stop                Stop video-loop
/vidsrc                      Switch video source

## Short commands

Below is the global registry of baresip short commands.

```
space    
!
"
#      Send DTMF event
$
%
&
'
(
)
*      Send DTMF event
+
,
-      
.
/      Reserved for long command prefix
0      Send DTMF event
1      Send DTMF event
2      Send DTMF event
3      Send DTMF event
4      Send DTMF event
5      Send DTMF event
6      Send DTMF event
7      Send DTMF event
8      Send DTMF event
9      Send DTMF event
:
;
<      Set previous contact
=      
>      Set next contact
?
@      Set current call <line>
A      Audio stream
B
C      List contacts
D      Dial current contact
E      Cycle video encoder
F
G
H      Hold previous call
I      Send Re-INVITE
J
K
L      Resume previous call
M      Message current contact
N
O
P
Q
R
S      Statusmode toggle
T      Toggle UAs
U
V      Video stream debug
W
X      Call resume
Y
Z
[      Set presence status online
\
]      Set presence status offline
^
_
`
a      Accept incoming call
b      Hang up call (Bye)
c      Call status
d      Dial
e      Cycle audio encoder
f      Full-screen video
g
h      Help menu
i      SIP debug
j
k
l      List active calls
m      Call audio mute/un-mute
n      Network debug
o      Send OPTIONS
p
q      Quit
r      Registration info
s      System info
t      Transfer current call
u      UA debug
v
w
x      Call hold
y      Memory status
z
{
|      
}
```