<img src="https://github.com/Izzygit/TrickandTrailReleases/assets/126716104/13087f75-0efc-4c5b-9887-fb92d676e6d3" width="500" img align="right">

# Traction Control
1. <a href="#what">What does traction control do?</a>
1. <a href="#why">What is beneficial about traction control?</a>
1. <a href="#limit">What is the limitations of traction control?</a>
1. <a href="#parameters">Parameters</a>
1. <a href="#tips">Tips</a>


<a name="what" />

## What does traction control do?
The acceleration of the wheel is monitored. When the acceleration exceeds what would normally be possible with traction, the motor enters traction control. This is possible because the free spin acceleration of the motor tends to be much higher than if the motor is loaded. 

When in traction control the current output to the motor is zero. When the output is reduced to zero the acceleration and ERPM of the motor follows a relatively predictable pattern that can be tracked to determine when we have regained traction. If the motor is completely in free spin, the acceleration will typically reverse as soon as the motor output stops, indicating a rapid deceleration. If this is the case, we can flag that it has occurred, then wait for the acceleration to change direction again. This would indicate that we have regained traction since another sign change would mean that the motor has be acted on by outside forces. 

However, this is not the only situation that can happen. If traction is lost but there is still some influence from the terrain, the motor acceleration may not reverse. In this case we wait for the the acceleration to reduce instead. Once it reduces below a certain threshold we can flag it and wait for our signal that traction has been regained. In this case that signal would be an increase in acceleration after it has reduced. Again, this indicates that the motor is acted on by outside forces and we have regained traction.


<a name="why" />

## What is beneficial about traction control?
* Limits free wheel spin while in the air
* Limits tire bite when landing
* Allows for a chance at recovery when losing traction while carving, uphills, and downhills.

<a name="limit" />

## What are the limits of traction control?
As a one wheeled, self-balancing board, there are naturally limits to how well traction control can work because traction is how the board balances. To regain traction after it is lost at speed requires a quick reaction from the rider. For instance, if you are pushing uphill and traction is lost the nose will still dip. It is up to the rider to shift their weight back and reduce demand. Or else the nose will continue to go down and when traction control ends the board will start again with a high demand and likely lose traction again. This is also true for downhill. If you are too heavy on the tail when traction is lost, there is not much of a chance of regaining it.

Another limit of traction control is the loop hertz used in the VESC, 832hz for little focers. Ideally, traction control would happen on a time scale that is so fast it would switch on and off at such a rate that it would act as a PWM to reduce current demand and prevent loss of traction all together. This is not possible with the current loop rate. I estimate that the loop rate would have to be 10 to 100 times faster for traction control to function in this way, but I continue to think and develop the code with this goal in mind.

<a name="parameters" />

## Parameters


### Wheelslip Acceleration Start (change in ERPM per loop cycle)
This is the value that defines when the motor no longer has traction and should enter traction control. More powerful motors and batteries will likely require higher values to prevent nuisance trips when rapidly accelerating or surging. For 15s hypercore setups 35 works well.

### Wheelslip Acceleration End (change in ERPM per loop cycle)
After the board enters traction control the current output goes to zero. This causes a rapid deceleration of the motor. This defines when the initial wheelslip that started traction control has ended. Now we can wait for the motor to receive acceleration from outside forces to indicate that traction has been regained. Values too low will cause traction control to end too late while values too high will leave too soon.

### Wheelslip Margin (change in ERPM per loop cycle)
This is the amount of acceleration the motor has to experience before exiting traction control. Values too high will leave traction control too late and values too low will leave traction control too soon.

### Wheelslip Scale Acceleration (-)
At lower ERPM the motor is capable of high accelerations. For this reason we apply a scaler to the wheelslip start acceleration value. This value applies linearly, 100% at 0 ERPM to 0% at wheelslip scale ERPM.


### Wheelslip Scale ERPM (ERPM)
At lower ERPM the motor is capable of higher accelerations. For this reason we apply a scaler to the wheelslip start acceleration value. This value applies linearly, 100% at 0 ERPM to 0% at wheelslip scale ERPM.

<a name="tips" />

## Tips
* Current default tunes are for 15s hypercore motor.
* Larger motors are going to have different acceleration and deceleration profiles due to the weight of the hub and power of the motor.
* In a situation where you are going to lose traction no matter what, like very steep and loose uphill and downhill, traction control won't help you. It is just not that sophisticated. I believe much more precise hardware would be required to do this would a one wheeled board.
* There is a situation that causes some unexpected nose dip. When you are landing from being in the air. If you cause a large amount of reverse wheel spin while in the air, you will land with a good amount of tire bite. When you land the reverse wheel spin will switch direction with a large acceleration and this will cause traction control to engage. Because you continue to roll normally the end conditions do not engage. However since wheel spin without motor current is general very predictable the board will detect that something is wrong and the traction control will time out. The result is a quick nose dip that, while not particularly dangerous, you will notice. The best way to avoid this is to keep good control of your wheel spin while in the air and when you stomp the landing make sure you are pushing the nose and tail equally.
* If Wheelslip Acceleration Start is too low you will notice the motor click when acceleration quickly or surging. To find this limit I tend to start at about 4-8 mph and surge the board, committing my weight to the nose to get the most out of the surge. 
* To dial in wheel slip acceleration end and wheelslip margin I tend to keep them close together with Margin a little higher than End. If wheelslip acceleration end is too low you might find the board not exiting traction control and seems to basically just turn off. If wheelslip acceleration end is too high you will notice more wheel slipping generally.
* I find that the board could turn off at times when I was doing reverse skids (de-weighting and pushing the motor to reverse while moving forward). This is because my stop condition was too quick and easy. I changed to 500 ms and 200 ERPM (from 350ms 300 ERPM), but my front footpad is also custom so it may not be a problem for others.
* To get a feel for the behavior I recommend testing on grass. Acceleration and decelerate the board while de-weighting to break traction. Flight fins or similar make this easier since you can pull upward on the footpads also.
 

