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
### SENSOR
In the MisBKIT GUI, you can directly set the adress that you want to use for the sensors, just select OSC as output and change the field on the right. You can then directly listen the value of the sensor at the given adress.
If you want to set the sensor value from OSC, select the OSC as input in the MisBKIT GUI.