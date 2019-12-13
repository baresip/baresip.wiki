SIP over Websockets is currently an experimental feature.

Apply this patch to libre:

https://gist.github.com/alfredh/227f9ef4ee4b0203a647ff5e723b5493

Apple this patch to baresip:

https://gist.github.com/alfredh/44a84c6e48d0574e446c21e0bc102958


## Sample accounts


```
"Mr. User" <sip:username@sip.antisip.com>;auth_pass=XXXX;outbound="sip:sip.antisip.com:8080;transport=ws"
"Mr. User" <sip:username@sip.antisip.com>;auth_pass=XXXX;outbound="sip:sip.antisip.com:4443;transport=wss"
```


## SIP Trace

```
#
WSS 10.0.1.12:62184 -> 91.121.30.149:4443
REGISTER sip:sip.antisip.com SIP/2.0
Via: SIP/2.0/WSS 10.0.1.12:9;branch=z9hG4bK5dea39472733013f;rport
Contact: <sip:alfredh-0x7fda81c51ac0@10.0.1.12:9;transport=wss>;expires=3677;+sip.instance="<urn:uuid:bb2fe713-df57-403b-eec0-64c433aedd09>"
Max-Forwards: 70
Route: <sip:sip.antisip.com:4443;transport=wss;lr>
To: <sip:alfredh@sip.antisip.com>
From: "Anti Alf" <sip:alfredh@sip.antisip.com>;tag=ff27bde38a20004b
Call-ID: e9632369feae98ed
CSeq: 24358 REGISTER
User-Agent: baresip v0.6.5 (x86_64/darwin)
Allow: INVITE,ACK,BYE,CANCEL,OPTIONS,NOTIFY,SUBSCRIBE,INFO,MESSAGE,REFER
Content-Length: 0


#
WSS 91.121.30.149:4443 -> 10.0.1.12:62184
SIP/2.0 401 Unauthorized
Via: SIP/2.0/WSS 10.0.1.12:9;branch=z9hG4bK5dea39472733013f;rport=38007;received=84.208.97.1
To: <sip:alfredh@sip.antisip.com>;tag=3fff72771323d080125777a3d95c3d38.6ced09d2
From: "Anti Alf" <sip:alfredh@sip.antisip.com>;tag=ff27bde38a20004b
Call-ID: e9632369feae98ed
CSeq: 24358 REGISTER
WWW-Authenticate: Digest realm="sip.antisip.com", nonce="XfPvel3z7k7XYvJgirjPxtxK+/vCH8/q", qop="auth"
Server: kamailio (5.3.1 (x86_64/linux))
Content-Length: 0


#
WSS 10.0.1.12:62184 -> 91.121.30.149:4443
REGISTER sip:sip.antisip.com SIP/2.0
Via: SIP/2.0/WSS 10.0.1.12:9;branch=z9hG4bK213d1f75be87ef82;rport
Contact: <sip:alfredh-0x7fda81c51ac0@10.0.1.12:9;transport=wss>;expires=3677;+sip.instance="<urn:uuid:bb2fe713-df57-403b-eec0-64c433aedd09>"
Max-Forwards: 70
Authorization: Digest username="alfredh", realm="sip.antisip.com", nonce="XfPvel3z7k7XYvJgirjPxtxK+/vCH8/q", uri="sip:sip.antisip.com", response="96fb0cfc7d6328486952c82aa91dd89e", cnonce="32048e705c356cd6", qop=auth, nc=00000001
Route: <sip:sip.antisip.com:4443;transport=wss;lr>
To: <sip:alfredh@sip.antisip.com>
From: "Anti Alf" <sip:alfredh@sip.antisip.com>;tag=ff27bde38a20004b
Call-ID: e9632369feae98ed
CSeq: 24359 REGISTER
User-Agent: baresip v0.6.5 (x86_64/darwin)
Allow: INVITE,ACK,BYE,CANCEL,OPTIONS,NOTIFY,SUBSCRIBE,INFO,MESSAGE,REFER
Content-Length: 0


#
WSS 91.121.30.149:4443 -> 10.0.1.12:62184
SIP/2.0 200 OK
Via: SIP/2.0/WSS 10.0.1.12:9;branch=z9hG4bK213d1f75be87ef82;rport=38007;received=84.208.97.1
To: <sip:alfredh@sip.antisip.com>;tag=3fff72771323d080125777a3d95c3d38.6ced09d2
From: "Anti Alf" <sip:alfredh@sip.antisip.com>;tag=ff27bde38a20004b
Call-ID: e9632369feae98ed
CSeq: 24359 REGISTER
Contact: <sip:alfredh-0x7fda81c51ac0@10.0.1.12:9;transport=wss>;expires=3677;received="sip:84.208.97.1:38007;transport=ws";+sip.instance="<urn:uuid:bb2fe713-df57-403b-eec0-64c433aedd09>"
Server: kamailio (5.3.1 (x86_64/linux))
Content-Length: 0
```
