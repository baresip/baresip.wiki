## PulseAudio AEC
Enable acoustic echo canceller with PulseAudio



##### Edit pulse config File:

In the end of the file /etc/pulse/default.pa or if you are using running pulseaudio with --system edit: /etc/pulse/system.pa
```
load-module module-echo-cancel source_name=baresip aec_method=webrtc format=s16le rate=8000 channels=1
set-default-source baresip
set-default-sink 2
```
the option set-default-sink 2 can change in your system, that´s because of the number of devices that you can have in your system, for example hdmi.analog-stereo.



#### Restart and Confirm your sink:
Restart your pulseaudio server and verify if your sink and source was properly created:
```
pacmd list-sources
pacmd list-sinks
```
And confirm if driver: <module-echo-cancel.c> was loaded in your default sink.



#### Enable Module pulse.so on Baresip

To enable the module, uncomment the following line in _˜/.baresip/config_
```
Edit Baresip config to use pulse module.
audio_player            pulse
audio_source            pulse
audio_alert             pulse

# Audio driver Modules
#module                 alsa.so
module                  pulse.so
```
To Compile baresip with pulse module support use (sudo apt-get install libpulse-dev).



#### Testing
Start the baresip and test the echo cancellation.



#### Tips
If you are using compiled version of pulse you will need change your env vars to
```
export PULSE_SERVER="unix:/usr/local/var/run/pulse/native"
```
For running pulse in system mode you can use:
```
ExecStart=/usr/local/bin/pulseaudio -p /usr/local/lib/pulse-10.0/modules/ -n -F /usr/local/etc/pulse/system.pa --system --disallow-exit=1 --disable-shm=1 --fail=1
```

