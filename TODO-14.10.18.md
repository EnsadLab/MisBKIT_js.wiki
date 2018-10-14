### GUI
* missing asset : sensor-min-icon.png & sensor-max-icon.png
* CM9 pannel is hidden by Motors'menu. ( I added a dummy 'plug' to push CM9 down' )
* Script needs a name input for filename. ( or a button [save as] )
* Generic functions to manage 'context menus' ( edit / remove )
* Motor Reset: a way to set the current position as 'reset position'
* Motor : a way to set the speed of joint-mode

### CODE
* MotorMapping is broken ?.
  ( IMHO: should be simplified (use dxl.settings ) and moved into MidiManager )
* SettingManager : folders are created and ready only at first launch.(not a real issue)
   Anyway managing projects will deeply change setting management.
* MotorManager:   ... ... ...
* AnimManager:    ... ... ...
* SensorManager:  ... ... ...

