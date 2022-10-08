# GZRTP
The module 'gzrtp' implements ZRTP cryptographic key agreement protocol for encryption of voice and video streams of calls.

## Build
The module depends on zrtpcppcore library. Build it using the following commands at the same directory where baresip source is located:
* git clone https://github.com/juha-h/ZRTPCPP.git
* cd ZRTPCPP
* mkdir build
* cd build
* cmake -DCMAKE_POSITION_INDEPENDENT_CODE=1 -DCORE_LIB=1 -DSDES=1 -DBUILD_STATIC=1 ..
* make

After these steps, baresip build finds the library and includes gzrtp module in resulting baresip application.

## Enable Module
To enable the module in a baresip instance, un-comment the following line baresip's config file:

module gzrtp.so

## Usage
To allow usage of ZRTP in an account, add the following parameter to account's configuration:

;mediaenc=zrtp

If the peer of a call supports ZRTP, you can during the call verify the peer using menu command:

/zrtp_verify \<session id>

or un-verify an already verified peer using menu command:

/zrtp_unverify \<session id>

