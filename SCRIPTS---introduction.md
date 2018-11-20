The **script panel** of MisBKIT allows you to create, load and save scripts and is written in javascript.
You can directly:
* control the speed and angle positions of the motors
* send or receive osc, midi or dmx messages
* listen to the midi controller or simply to key events from your laptop
* get the datas from sensors
* use every javascript syntax that you need (to your own risks...)

There are multiple ways to create a sequence of actions.
the most easy way to is to use the setup() and loop() method (see example minimal.js):

``` javascript
// called once when started 
this.setup = function() {
    // do something...
}

// called roughly every 50ms 
this.loop = function( t ) {
    // t gives the time since the loop function has been entered (in milliseconds)
    this.log( " duration:",t) 
}
```
There are three methods that will be used throughout the code that we briefly introduce here:
``` javascript
timeout (1000)  // starts a timer that will last for 1000 milliseond - 1second.
```
``` javascript
next("functionName", 1000)  // starts the function "functionName" in 1000ms - 1s
```
``` javascript
goto("functionName", 1000)  // takes effect immediately and last for 1000ms
```

Since it is very handy in programming that you can execute some steps that will only be executed once before entering a loop of actions, there are multiple ways of doing this:

* Using `this.first` and `this.last` (see example scripts/random_simple.js)
``` javascript
this.loop = function(t){
  
  if(this.first) {         // true when entering 'task function'
  	  timeout (1000)   // sets the timeout in milliseconds (1000 ms = 1s)
	  // do something at start...
  }
  
  // MAIN LOOP: do something for every frame...
  
  if(this.last) {          // true when timeout is reached
          // do something at end...
  }

}
```
* Using `_init` and `_end` (see example scripts/init_end.js)

Say you have a function called `task1()`, if you add the strings `_init` and `_end` at the end of the function's name, like `task1_init()` and `task1_end()`, then:

`task1_init()` will be called once before calling `task1()`, and `task1_end()` will be called once when the timeout is over.

``` javascript
this.task1_init = function(){
        timeout(5000) // "task1" duration : 5 seconds
}

this.task1 = function( t ){
	// do something...
}

/* called once at timeout */
this.task1_end = function( t ){
	// do something...
	// for example, call the next task:
	next("task2")
}
```
* more complex examples using the `next()` function can be found in scripts/random_pause.js and scripts/chaining.js)
* example using `goto()` and `next()` can be found in scripts/sequence.js

