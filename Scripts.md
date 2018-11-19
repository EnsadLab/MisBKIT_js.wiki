The **script panel** of MisBKIT allows you to create, load and save scripts and is written in javascript.
You can directly:
* control the speed and angle positions of the motors
* send or receive osc, midi or dmx messages
* listen to the midi controller or simply to key events from your laptop
* get the datas from sensors
* use every javascript syntax that you need (to your own risks...)

the most easy way to is to use the setup() and loop() method (see example minimal.js):

```
// called once when started 
this.setup = function(){
    // do something...
}

// called roughly every 50ms 
this.loop = function( t ){
    this.log( " duration:",t) //in milliseconds
}
```