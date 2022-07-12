# Module: Mixminus Conference Call (audio only)

Activate `mixminus` filter module in `~/.baresip/config`:
```
# Audio filter Modules (in encoding order)
module                 mixminus.so
```
By default baresip sets other calls on hold (configureable with `call_hold_other_calls`). With mixminus you can press `z` to start a conference with all connected calls (active and on hold).