## ALSA
Advanced Linux Sound Architecture (ALSA) audio driver module

### Build Module:
Install the required packages:

##### Debian:

```sudo apt-get install libasound2-dev ```

##### CentOS/RHEL

```sudo yum install alsa-lib-devel```

#### Compile Baresip
```
# make && make install
  CC [M]  build-x86_64/modules/alsa/alsa.o
  CC [M]  build-x86_64/modules/alsa/alsa_src.o
  CC [M]  build-x86_64/modules/alsa/alsa_play.o
  LD [M]  alsa.so


...
```

#### Enable Module 
_NOTE: Alsa is enabled by default configuration_

To enable the module, uncomment the following line in _˜/.baresip/config_

```
# Audio driver Modules
module                  alsa.so

```

To configure the module, use the #Audio section in _˜/.baresip/config_

```
# Audio
audio_player            alsa,default
audio_source            alsa,default
audio_alert             alsa,default
audio_srate             8000-48000
audio_channels          1-2
```

### Usage

The module will automatically be loaded and utilized when enabled:
``` 
ausrc: alsa
auplay: alsa

```

--------------------

# Additional Examples:

## ALSA Loopback Audio
The following configuration will create a Baresip _"echo test"_ application on systems without a physical soundcard.

### Enable ALSA Loopback module

```modprobe snd-aloop```


### Configure ALSA Virtual Interfaces
Edit _˜/.asoundrc_
```
# playback PCM device: using loopback subdevice 0,0
pcm.amix {
  type dmix
  ipc_key 219345
  slave.pcm "hw:Loopback,0,0"
}

# capture PCM device: using loopback subdevice 0,1
pcm.asnoop {
  type dsnoop
  ipc_key 219346
  slave.pcm "hw:Loopback,0,1"
}

# duplex device combining our PCM devices defined above
pcm.aduplex {
  type asym
  playback.pcm "amix"
  capture.pcm "asnoop"
}

# ------------------------------------------------------
# duplex plug device
pcm.loop {
  type plug
  slave {
    pcm {
      type asym
      playback.pcm "amix"
      capture.pcm "asnoop"
    }
  }
}

# ------------------------------------------------------
# for jack alsa_in and alsa_out: looped-back signal at other ends
pcm.ploop {
  type plug
  slave.pcm "hw:Loopback,1,1"
}

pcm.cloop {
  type dsnoop
  ipc_key 219348
  slave.pcm "hw:Loopback,1,0"
}

# ------------------------------------------------------
# default device

pcm.!default {
  type plug
  slave.pcm "aduplex"
}
```

#### List ALSA Loopback module HW address

```aplay -l```


### Baresip Configuration
Configure Baresip to utilize the new virtual audio interfaces in _˜/.baresip/config_
```
audio_player            alsa,hw:0,0
audio_source            alsa,hw:0,1
```

### Test
Call your Baresip loopback instance and verify inbound audio being looped back to you.


---

### Troubleshooting

#### Lost Samples When an ALSA Playback Channel is Closed

The playback module drops any samples still in the ALSA pipeline when closing the channel.

On some platforms, this can lead to the last audio samples in the stream being lost and not played out.
This is usually most noticeable when playing short tones using the tone player.

Some possible workarounds:

- Add silence padding to the end of the tone files.
- Revert the call to `snd_pcm_drop` to `snd_pcm_drain` (see #520).
  - Warning: this blocks the main thread until the samples are drained, and may lead to lock-ups on some platforms (see #1135).
