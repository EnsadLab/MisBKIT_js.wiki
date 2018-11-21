Python scripts can be easily integrated in the MisBKIT environment.
Load them directly in the MisBKIT GUI through the Python Connexion that is visible on the left of the Gui.

You can find some examples in the `Python` directory of your `MisBKIT` folder.

---
In your python script, in order to execute code in the MisBKIT environment, just print out on the console the desired functions that you want to call.

Some examples:
### MOTOR
* move the motor with index 0 to the position -90
``` javascript
print("dxl.angle 0 -90")
``` 
---
* set the speed to 50 of the motor with index 0 
``` javascript
print("dxl.speed 0 50")
``` 
---
* set the mode to joint of the motor with index 0. Can be either joint or wheel
``` javascript
print("dxl.mode 0 joint")
``` 
---
### SENSOR
* get the value of a sensor with name "sensorTest"
``` javascript
print("sensor.getValue sensorTest")
txt = sys.stdin.readline()  // works with python 2.7 and python 3.2
``` 
example:
``` python
while True:
  print("sensor.getValue mySensor")
  value = sys.stdin.readline()
  #use or store this value 
  sleep(0.05)
```
---
* set the value 50 to a sensor with name "sensorTest"
``` javascript
print("sensor.setValue sensorTest 50")
```
example sinus:
``` python
a = 0
while True:
  s = math.sin( a )
  a += 0.2
  print("sensor.setValue mySensor "+str(s))  #OK with python 2.7 & python3)
  sleep(0.05)
```
 
---
### ANIM
* start an anim with name "randomTest"
``` javascript
print("anim.start randomTest")
``` 
---
* stop an anim with name "randomTest"
``` javascript
print("anim.stop randomTest")
``` 
---
* loop an anim with name "randomTest"
``` javascript
print("anim.loop randomTest")
``` 
---