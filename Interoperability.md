## Baresip Interoperability

This page shows the interoperability between baresip and other SIP endpoints.

If you have used Baresip with a specific endpoint, please add your results to this page

**NOTE: THIS IS A WORK IN PROGRESS**

<br>

----

#### SIP Soft-Phones
| Endpoint   | Version       | Calls | Reg | Audio | Video      | Sec     | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Antisip    | Android       | OK    | OK  | OK    | VP8,H.264  | TLS,RTP |  |  
| Bria       | Android       | OK    | n/a | OK    | VP8        |         |  |
| Bria       | WIN7          | OK    | n/a | OK    | H.264      |         |  |
| Bria       | iPhone        | OK    | n/a | OK    | H.264      |         |  |
| CSipSimple | Android       | OK    | n/a | OK    | -          | ZRTP    |  |
| Jitsi      | 2.4/Mac       | OK    | n/a | OK    | Opus+H.264 | n/a     |  |
| Jitsi      | 2.9.5478/Linux| OK    | n/a | OK    | VP8 ok     | SRTP,ZRTP|  |
| *Linphone* | 3.6.1/Ubuntu  | OK    | -   | OK    |            | -       |  |
| *Linphone* | iPhone 4.1    | OK    | -   | OK    | H.265      | ZRTP    |  |
| microSIP   | 3.19.14       | OK    | n/a | OK    |            |         | Does not support fragmented RTP packets. Does not provide ptime. |
| Telephone  | 1.2.6 OSX     | OK    | -   | OK    | n/a        |         |  |
| X-lite OSX | 4.9.8         | OK    | -   | OK    | H.263      | -       |  |
| Zoiper     | 3.3           | OK    | OK  | OK    | n/a        | SRTP    |  |
| Zoiper     | Android - 1.51 | OK    | OK  | OK    | H.264 (Premium) |     |  |  
----

#### SIP Phones
| Endpoint      | Version  | Calls | Reg | Audio | Video | Sec | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| *Grandstream* | GPX 2200 | OK | -  | OK |        | TLS |  |
| *QuantumST*   | 3.5.3g   | OK | -  | OK | n/a    |     |  |
| *Yealink*     | VP530    | OK | OK | OK | H.264  |     |  |
| *Polycom*     | VVX 500  | OK | -  | OK | H.263, H.264 using x264 |     |           |
| *Umac MK2*    | ?        | OK | -  | OK | n/a                     |     |  EBU/ACIP |
| *TANDBERG/81* |F9.3.4 PAL| OK | -  | OK | H.263, H.264            |     |           |
| *Cisco C20*   |TC7.3.14  | OK | -  | OK | H.264                   |     |           |
| *Cisco C90*   |?         | OK | -  | OK | H.264                   |     |           |
----

#### Professional SIP Audio-over-IP Appliances, Apps and Software
| Endpoint                                           | Version  | Calls | Reg | Audio | Video | Sec | Notes |
| -------------------------------------------------  | -------- | ----- | --- | ----- | ----- | --- | ----- |
| Orban Opticodec 7600                               | 5.11.115 | OK    | n/a | OK*   | n/a   |     | Does not support fragmented RTP packets. Fixed ptime=4 |
| AVT MAGIC ACip3                                    | 1.911    | OK    | n/a | OK*   | n/a   |     | Does not support fragmented RTP packets. Does not provide ptime. |
| Technica Del Arte LUCI® Studio 4                   | 4.6.22   | OK    | n/a | OK*   | n/a   |     | Does not support fragmented RTP packets. Does not provide ptime. |
| Technica Del Arte ARD muPRO App (LUCI® Live) (iOS) | v2.0.4   | OK    | n/a | OK*   | n/a   |     | Does not support fragmented RTP packets. Does not provide ptime. |

* See detailed Codec interoperability table
----

#### SIP Soft-Switches / Proxies / B2BUA
| Endpoint | Version | Calls | Reg | Audio | Video | Sec | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| *Kamailio* | `4.x` | OK | OK |    |  | TLS  |   |
| *FreeSWITCH* | `1.8` | OK | OK | OK | OK | TLS |  |
| *Sip:Wise* C5 | `3.6.x` | OK | OK | OK | OK | TLS |  |
| *NSN* hiQ | `r14` | OK | OK | G711 |   |   |   |
| *Genband* CS2k |   | OK | OK | OK |   |   |   |
| *Genband* Q20 |   | OK |    | OK |   |   |   |
| 3CX | 14  | OK |  OK  | OK |  OK |   |   |
| Uniteme | 17.10 | OK | OK | OK | OK |    |   |
| sipXcom | 17.10 | OK | OK | OK | OK |    |   |
| TANDBERG/4120 | X7.2.4 | OK | OK | OK | OK |    |   |
----

#### SIP Gateways
| Endpoint | Version | Calls | Reg | Audio | Video | Sec | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| *Portech MV378* | n/a | OK |   | G711 |   |   |  GSM |
| *Nuance Voice Platform* | 6.0.7 | OK |   | G711 |   |   |  GSM |


----

#### WebRTC endpoints
| Endpoint | Version       | Calls | Audio          | Video | Sec       | Notes        |
| -------- | ------------- | ----- | -------------- | ----- | --------- | ------------ |
| Chrome   | 75.0.3770.100 | OK    | Opus           | VP8   | DTLS-SRTP | JsSIP 3.3.6  |
| Chrome   | 77.0.3865.90  | OK    | G711,G722,Opus | -     | DTLS-SRTP | SIP.js/0.7.8 |
| Chrome   | 78.0.3904.87  | OK    | G711,G722,Opus | -     | DTLS-SRTP | SIP.js/0.7.8 |
| Chrome   | 79.0.3945.88  | OK    | G711,G722,Opus | VP8,H264 | DTLS-SRTP |           |
| Chrome   | 80.0.3987.122 | OK    | G722           | VP8      | DTLS-SRTP |           |
| Chrome   | 81.0.4044.113 | OK    | Opus           | VP8      | DTLS-SRTP |           |
| Chrome   | 85.0.4183.83  | OK    | Opus           | VP8      | DTLS-SRTP |           |
| Chrome   | 86.0.4240.111 | OK    | Opus           | VP8      | DTLS-SRTP |           |
| Chrome   | 88.0.4324.150 | OK    | Opus           | VP8      | DTLS-SRTP |           |
| Chrome   | 89.0.4389.82  | OK    | Opus           | H264     | DTLS-SRTP |           |
| Chrome   | 91.0.4472.77  | OK    | Opus,G722      | H264,VP8 | DTLS-SRTP |           |
| Chrome   | 92.0.4515.107 | OK    | Opus,G722      | H264,VP8,VP9 | DTLS-SRTP |           |
| Chrome   | 93.0.4577.82  | OK    | Opus,G722      | H264,VP8,VP9 | DTLS-SRTP |           |
| Chrome   | 94.0.4606.61  | OK    | Opus           | VP8          | DTLS-SRTP |           |
| Chrome   | 95.0.4638.54  | OK    | G711,G722,Opus | VP8,H264     | DTLS-SRTP |           |
| Chrome   | 97.0.4692.99  | OK    | Opus           | VP8          | DTLS-SRTP |           |
| Chrome   | 100.0.4896.75 | OK    | Opus           | VP8          | DTLS-SRTP |           |
| Chrome   | 102.0.5005.115| OK    | Opus           | VP8,H264     | DTLS-SRTP | v2.4.0    |
| Chrome   | 103.0.5060.114 MacOS | OK | Opus       | H264         | DTLS-SRTP AES_CM_128_HMAC_SHA1_80 | v2.5.0    |
| Chrome   | 105.0.5195.125| OK    | Opus,G722      | VP8,VP9,H264 | DTLS-SRTP AES_CM_128_HMAC_SHA1_80 | v2.7.0    |
| Chrome   | 107.0.5304.87 | OK    | Opus           | VP8,VP9,H264 | DTLS-SRTP AES_CM_128_HMAC_SHA1_80 | v2.9.0    |
| Chrome   | 108.0.5359.124 | OK   | Opus           | H264         | DTLS-SRTP AES_CM_128_HMAC_SHA1_80 | v2.10.0    |
| Chrome   | 112            | OK   | G711,G722,Opus | H264,VP9     | DTLS-SRTP AES_CM_128_HMAC_SHA1_80 | v3.1.0     |
| Chrome   | 113.0.5672.92  | OK   | Opus           | VP8          | DTLS-SRTP AES_CM_128_HMAC_SHA1_80 | v3.1.0     |
| Chrome   | 114.0.5735.106 | OK   | Opus           | VP8          | DTLS-SRTP AES_CM_128_HMAC_SHA1_80 | v3.2.0     |
| Chrome   | 115.0.5790.114 | OK   | Opus           | H264         | DTLS-SRTP AES_CM_128_HMAC_SHA1_80 | v3.3.0     |
| Chrome   | 117.0.5938.88  | OK   | Opus           | H264         | DTLS-SRTP AES_CM_128_HMAC_SHA1_80 | v3.5.0     |
| Chrome   | 120.0.6099.199 | OK   | Opus           | H264         | DTLS-SRTP AES_CM_128_HMAC_SHA1_80 | v3.8.0     |
| Chrome   | 121.0.6167.139 | OK   | Opus           | H264         | DTLS-SRTP AES_CM_128_HMAC_SHA1_80 | v3.9.0     |
| Chrome   | 122.0.6261.94  | OK   | Opus           | H264         | DTLS-SRTP AES_CM_128_HMAC_SHA1_80 | v3.9.0     |
| Chrome   | 124.0.6367.78  | OK   | Opus           | H264         | DTLS-SRTP AES_CM_128_HMAC_SHA1_80 | v3.11.0     |
| Chrome   | 126.0.6478.115 | OK   | Opus           | H264,AV1     | DTLS-SRTP AES_CM_128_HMAC_SHA1_80 | v3.13.0     |
| Chrome   | 129.0.6668.101 | OK   | Opus           | H264,AV1     | DTLS-SRTP AES_CM_128_HMAC_SHA1_80 | v3.16.0     |
| Chrome   | 130.0.6723.70  | OK   | Opus           | H264,AV1     | DTLS-SRTP AES_CM_128_HMAC_SHA1_80 | v3.16.0     |
| Chrome   | 131.0.6778.109 | OK   | Opus           | H264         | DTLS-SRTP AES_CM_128_HMAC_SHA1_80 | v3.17.0     |
| Chrome   | 132.0.6834.84  | OK   | Opus           | H264         | DTLS-SRTP AES_CM_128_HMAC_SHA1_80 | v3.19.0     |
| Chrome   | 133.0.6943.127 | OK   | Opus           | H264         | DTLS-SRTP AES_CM_128_HMAC_SHA1_80 | v3.20.0     |
| Chrome   | 135.0.7049.42  | OK   | Opus           | H264         | DTLS-SRTP AES_CM_128_HMAC_SHA1_80 | v3.21.0     |
| Chrome   | 136.0.7103.93  | OK   | Opus           | H264         | DTLS-SRTP AES_CM_128_HMAC_SHA1_80 | v3.22.0     |
| Chrome   | 137.0.7151.104 | OK   | Opus           | H264         | DTLS-SRTP AES_CM_128_HMAC_SHA1_80 | v3.23.0     |
| Firefox  | 68.0          | OK    | Opus           | VP8     | DTLS-SRTP | JsSIP 3.3.6  |
| Firefox  | 70.0.1        | OK    | G711,G722,Opus | VP8     | DTLS-SRTP | JsSIP 3.3.11 |
| Firefox  | 71.0          | OK    | G711,Opus      | VP8     | DTLS-SRTP | JsSIP 3.3.11 |
| Firefox  | 72.0.1        | OK    | G711,G722,Opus | VP8     | DTLS-SRTP |              |
| Firefox  | 73.0.1        | OK    | G722           | VP8     | DTLS-SRTP |              |
| Firefox  | 74.0          | OK    | Opus           | VP8     | DTLS-SRTP |              |
| Firefox  | 75.0          | OK    | Opus           | VP8     | DTLS-SRTP |              |
| Firefox  | 76.0          | OK    | Opus           | VP8,H264| DTLS-SRTP |              |
| Firefox  | 80.0          | OK    | Opus           | VP8     | DTLS-SRTP |              |
| Firefox  | 82.0.2        | OK    | Opus           | VP8,H264| DTLS-SRTP |              |
| Firefox  | 85.0.2        | OK    | Opus           | VP8,H264| DTLS-SRTP |              |
| Firefox  | 87            | OK    | Opus           | H264    | DTLS-SRTP |              |
| Firefox  | 88            | OK    | Opus           | H264    | DTLS-SRTP |              |
| Firefox  | 91            | OK    | Opus           | VP8,VP9 | DTLS-SRTP |              |
| Firefox  | 104.0.2       | OK    | Opus           | VP8     | DTLS-SRTP | v2.7.0       |
| Safari   | 15.2          | OK    | Opus           | H264    | DTLS-SRTP |              |
| Safari   | 15.5          | OK    | Opus           | H264    | DTLS-SRTP AES_CM_128_HMAC_SHA1_80 | v2.5.0 |
| Safari   | 16.1          | OK    | Opus           | H264    | DTLS-SRTP AES_CM_128_HMAC_SHA1_80 | v2.11.0 |
| Safari   | 16.5          | OK    | Opus           | H264    | DTLS-SRTP AES_CM_128_HMAC_SHA1_80 | v3.3.0 |
| Safari   | 17.0          | OK    | Opus           | H264    | DTLS-SRTP AES_CM_128_HMAC_SHA1_80 | v3.5.0 |
| Safari   | 18.6          | OK    | Opus           | H264,H265 | DTLS-SRTP AES_CM_128_HMAC_SHA1_80 | v4.2.0 |
| Safari   | 26.4          | OK    | Opus           | VP8       | DTLS-SRTP AES_CM_128_HMAC_SHA1_80 | v4.8.0 |


----

#### Routers and gateways
| Model               | Version | SIP | NATPMP | PCP |
| ------------------- | ------- | --- | ------ | --- |
| AirPort Express     |         | n/a |        |     |
| AirPort Extreme     | 7.7.3   | n/a | OK     |     |
| AVM Fritz!Box 3490  | 06.83   | OK  |        |     |