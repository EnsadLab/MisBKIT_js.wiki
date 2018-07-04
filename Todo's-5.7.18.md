### General
* beeing able to save/load project => Add this to the menu bar
* tooltips => organise a 2-3 hours session with Filipe after the new version is implemented.
* change "add *** " to "new *** " => Same logic everywhere with "new" and "load". For now, wait for the motors for when we'll have more specs.
* Osc panel: grey area with a more advanced part where we can add new connections (IP, input port, output port)
* right click: design will be changed and generally more present
* cleaning.. html, misGui, motors, animations
* fusion Osc and mobilizing? -> to think about..

### Sensors
* auto-calibration of the min and max values of the sensor
* add input field for threshold value (bug) => check later with C.
* beeing able to change/save order of the outputs (bug) => check later with C.
* adding filters + add a grey dot to see the non-filtered values
* add multiple identical outputs

### Motors
* switch between different velocities min/max: will change the min and max values when we are in wheel mode and will change the velocity to use to reach a position when we are in joint mode.
* to think about: how to integrate other type of motors: basic servo-motors, step motors and etc...
* zero state => add button? (je me rappelle plus...):
   - wheel mode : button "zero"
   - joint mode : button "zero" + a way to define this "position zero" (a number or a button current position) 
* temperature (-> check alerts -> bug?) me rappelle plus..
   - alerts were displayed continuously, will be fixed easily.

### Animations
* button loop -> change it into a checkbox
* change logic of the animations.
1. click on "new" -> select between rec/generate sinus/trigger/random animations.
2. Button "rec" moves from motor panels to animation panels.
3. Define gui needs for the different animation types.
* ---- suggestion ----:
 1. [new] -> new animpannel of type "Rec"
    - user can check the motors to be recorded (round buttons in this panel )
    - then click [Rec/stop] in this pannel
 2. user can change the "animation type": dropdown( record , sinus , random , ... )
 3. user can access to params or tools specific of this type ( gear or right click )
 4. keep each anim panel simple. ( params+tools hidden ) 

### Scripts
* adding a new panel next to the Animations and Sensor panels.
* Textarea with buttons "new", "load", "save", "run" and "stop"