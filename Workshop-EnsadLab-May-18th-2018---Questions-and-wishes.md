
**Control angle of motor directly in a continuous way #20**  
Currently in "joint" mode we are limited to +-150 degrees. I would like to be able to continue turning.  
> this is a limitation of Dynamixel AX motors ( And common servo-motors ).
> Note that other Dynamixel motors, such as MX models, have a multi-turn mode. 
***

**Be able to change sensor under certain conditions #19**  
When you arrive at a certain point be able to change sensor.  
> I understand, but not so obvious when thinking about transition glitches and GUI.
  
***

**Control the same motor with two different sensors #18**  
We need to figure out how to do this in the interface.  
> And figure out what happens when these sensors vary simultaneously ...
> It is already possible with MIDI,OSC,... when only one of these is changing at a given time. 
> Related subjects:  "filter" and "multi-input". 
***

**Find a way to increase the torque of motors #17**  
We can do this by buying more expensive motors: but we can alternatively do this using gears.
***

**Offer mechanical parts such as gears, pistons, "bielles", pulleys #16**  
In particular, gears could be used to slow down motors or accelerate them and increase/decrease torque.

***

**Find a way to create stronger links than velcro #15**  
In some circumstances, velcro is too loose. For example, LEGO was mentioned as a way to create strong bonds. We should think about and propose ways in the kit to create stronger bonds.
> Rubber and velcro bands may be a solution in some situations.  
> Other propositions are welcome. 
***

**Integrate scripting #14**  
Without making the basic interface too complicated, it would be interesting to offer an option to script (in javascript likely), for example, this would allow to transform signals such as sensors, sliders, animations, etc
> yes, future work.
***

**Allow users to control motors at different rates of change (slow, fast) #13**  
Some users have said that it was hard to control motors very slowly because the control is too direct. There are many ways to allow users to control motors more slowly: we need to reflect on this in terms of UX design and make an appropriate choice.
> A "joint speed" control in the interface has to be designed.
***

**Create help panel in the GUI #12**  
In particular integrate instructions for OSC.
> future work
***

**Add smoothing of sensor values #11**  
Some sensors are very noisy: adding a simple smoothing feature (eg. using an exponential moving average) would be very useful. It could just be a checkbox "smooth".
> Yes , we intend to implement filters.  
> IMHO even a simple smoothing needs at least one parameter:  
>      default smoothing may often be "too much" or "not enough"

***

**Generalize the concept of animation #10**  
Animations as a sequence of values taken by a motor could be made more general.  
This would allow for example to do things such as:  
* generate animations (eg. sine waves, triangle waves, etc., noise, etc)
* trace / edit animations
* record animations (we have this already!)
* combine animations (take two animations and concatenate them)
* add animations (eg. generate a new wave by adding two waves)
* Then other operations can be applied to all animations.
> We have chosen first to rely on external tools for most of these features.
> Generalisation (animations,sensors,actuactors,controlers) is a big concern, software AND interface.
***

**Be able to control the amplitude and offset of animations #9**  
One could be able to play with the amplitude of the animation (as a %) and also possibly the offset (ie. the "average").  
Like for #8 we could be able to control this using sensors and OSC.
> related topic: generalisation
***

**Be able to control the speed of animations #8** 
One animation could be played at different speeds, thus generating different kinds of behaviors. There are different ways to do this but the most basic could be to have a control over the speed of the animation as a value in %.
Freebie: This would also allow very easily to control going backwards by selecting a negative %...
Also (maybe this needs a separate issue): We could control that speed using a sensor, OSC message, etc.
> related topic: generalisation
***

**Emphasize the visual feedback for the high-temperature blocking mechanism #7**  
It might be confusing for newbies that when reaching 67 degrees the motor stops. I would emphasize this situation visually, for example by blinking the temperature icon and changing the background of the motor object to show that it is being blocked. I would suggest asking a UX designer for their opinion on how best to represent this.
> already implemented by UX designer, available soon.
***

**Display visual representation of animation #6**  
It would be nice to be able to see how the value evolves in each animation with a simple graph of the movement of the motor. The mode (joint vs wheel) could be represented by the color of the graph line.

***

**Add start and end sliders for animation editor #5**  
When building animations, often I find it is hard to setup precisely a beginning and end, or to create a perfect loop. Being able to adjust the “true” beginning and end of the animation (using a pair of start+end sliders) would be a good feature.
> related to "Generalize animation"
***

**Add a button to go back to zero state for motor controls #4**  
It is currently hard to just “stop” the motors -- only the MIDI is able to do it with a single button. A button in the GUI that would bring a motor back to zero state would be good. I would also suggest adding a button at the top-level to reset all motors to zero state.
> OK, one more button.  
> A way to set the "zero" position was also considered.  
***

**Add an auto-calibration mode for the min & max of sensor #3**  
By activating this mode (toggle button) the min & max of the sensor would automatically adjust while the toggle is “on”. The user could choose to click it on and off only at the beginning, or leave it on for continuous auto-calibration.
> good suggestion
***

**Use sliders (rather than just number inputs) for min & max of sensors #2**  
Currently the interface is like this:

min                         max
 900                       2000
----o--------------------------      
Present the interface like this:

min                         max
 900                       2000
->|-o--------------------|<----      
(Here the >| and |< represent sliders that determine min and max values and can be moved freely).  
> Analogs values are in the range of [ 0 - 4095]. Sliders won't be precise enough.  
> With small usefull range, visualisation of sensor movement will be hardly perceptible.      