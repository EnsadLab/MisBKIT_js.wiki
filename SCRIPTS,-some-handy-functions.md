---
* change the mode of a motor:

``` javascript
dxl.mode(motorIndex,mode);
// motorIndex: 0-5
// mode: It can be either "joint" or "wheel"
``` 
---
* set the **velocity** of a _motor_ (be aware that the wheel mode has to be activated first):

``` javascript
dxl.speed (motorIndex, value)
// motorIndex: 0-5
// value: the desired velocity
``` 
---
* set the angle of a motor(be aware that the joint mode has to be activated first):
``` javascript
dxl.angle( motorIndex, value)
// motorIndex: 0-5
// value: the desired angle
``` 
---