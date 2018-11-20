### MOTOR
* change the **mode** of a **motor**:

``` javascript
// motorIndex: 0-5
// mode: It can be either "joint" or "wheel"
dxl.mode(motorIndex,mode);
``` 
---
* set the **velocity** of a **motor** (be aware that the wheel mode has to be activated first):

``` javascript
// motorIndex: 0-5
// value: the desired velocity
dxl.speed (motorIndex, value)
``` 
---
* set the **angle** of a **motor** (be aware that the joint mode has to be activated first):
``` javascript
// motorIndex: 0-5
// value: the desired angle
dxl.angle( motorIndex, value)
``` 
---
* set the **angle/speed** of the **motor** depending on the **mode**
``` javascript
// motorIndex: 0-5
// value: the angle or speed 
dxl.control( motorIndex, value)
``` 
---
* set the normalised **angle/speed** of the **motor** depending on the **mode**
``` javascript
// motorIndex: 0-5
// value: the normalised(0.0-1.0) angle or speed 
dxl.normControl( motorIndex, value)
``` 
---
### INTERPOLATION
* In order to interpolate between two values, you can use the `ramp` function. 
(for more details, see example scripts/ramp.js)
``` javascript
var myRamp = ramp(v0,v1,start_time,duration)
// v0: value 0
// v1: value 1
// start_time: when the interpolation will start
// duration: the duration time of the interpolation
``` 
* In the loop function, you can retrieve the interpolated value with:
``` javascript
var v = myRamp.value(t)
``` 
---
### SENSOR
* get the value of a sensor
``` javascript
var value = sensor.getValue(sensor_name)
this.log("sensor value:",value)
``` 
---
* set the value of a sensor
``` javascript
sensor.setValue(sensor_name, value)
``` 
---
* get/set the value of a sensor
``` javascript
sensor.value(sensor_name, value) // to set a value
var value = sensor.value(sensor_name) // to get the value
``` 
* activate/deactivate a sensor
``` javascript
sensor.activate(sensor_name)   // to activate a sensor
sensor.deactivate(sensor_name) // to deactivate a sensor
``` 
---
### ANIM
* to start an anim from a script
``` javascript
anim.start(anim_name)
``` 
---
* to end an anim from a script
``` javascript
anim.stop(anim_name)
``` 
---
* to loop an anim from a script
``` javascript
anim.loop(anim_name,onoff) // where onoff can be either true or false
``` 
---
### MIDI
* listen to **midi** events (see example scripts/midi.js)
``` javascript
// port: port name, for example "nanoKONTROL2 SLIDER/KNOB"
// c: channel
// t: type of midi message (CC - Control Change, NOTE on/off)
// d1: data1
// d2: data2
this.onMidi = function(port,c,t,d1,d2){ 
    this.log("Midi:",port,c,t,d1,d2)
    if( t==3 && d1==1 ){ //CC n° 1
        dxl.onNormControl( 1,d2/127) //angle or speed depending on mode   
    }
}
``` 
---
### KEY EVENTS
* listen to **key** event (see example scripts/onkey.js)
``` javascript
this.onKey = function( k ){
  this.log("key:",k)
  switch(k){
  case "ArrowUp":
    // do something...
  	break;
  case "s":
    // do something
    break;
  }
}
``` 
---
### DMX
* send DMX datas (see example scripts/dmx.js)
``` javascript
dmx.setRGB(2,255,0,255)
dmx.sendFrame()
``` 
---
* open and close DMX (see example scripts/dmx.js)
``` javascript
dmx.open()
dmx.close()
``` 
---
### OSC
* This is up to you what you want to send or receive. If you want to use the default OSC messaging protocol used in the MisBKIT environment, go to [OSC](https://github.com/EnsadLab/MisBKIT_js/wiki/OSC-introduction)
---
* send OSC messages (see example scripts/osc.js) 
``` javascript
// addr: the OSC address
// args: an array containing the OSC parameters
osc.send(addr,args);
``` 
---
* receive OSC messages (see example scripts/osc.js) 
``` javascript
this.onOSC = function(addr,args){  
  this.log("OSC:",addr,args ) 
}
``` 
---
