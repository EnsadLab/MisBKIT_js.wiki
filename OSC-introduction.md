### OSC input/output ports

In order to listen to OSC messages coming from other programs (processing/isadora/vvvv and etc...):
```
OSC default input port: 8001
```

In order to send OSC messages to other programs (like processing/isadora/vvvv and etc...):
```
OSC default output port: 8000
```

### OSC format

* Structure:
```
/mbk/manager/function/index_or_name/ value
```

### MOTOR
* change the mode of a motor:
```
/mbk/dxl/mode/motorIndex/ value
```
* set the velocity of a motor (be aware that the wheel mode has to be activated first):
```
/mbk/dxl/wheel/motorIndex/ value
```
* set the angle of a motor (be aware that the joint mode has to be activated first):
```
/mbk/dxl/joint/motorIndex/ value
```
### ANIM
* start an anim
```
/mbk/anim/start/anim_name/ 
```
* stop an anim
```
/mbk/anim/stop/anim_name/ 
```
* loop an anim
```
/mbk/anim/loop/anim_name/ 
```