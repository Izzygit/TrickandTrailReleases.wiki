# Traction Control
1. <a href="#what">What does traction control do?</a> <img src="https://github.com/user-attachments/assets/87932933-fb13-43db-9fc3-0ecdb481f051" width="500" img align="right">
1. <a href="#why">What is beneficial about traction control?</a>
1. <a href="#limit">What is the limitations of traction control?</a>
1. <a href="#parameters">Parameters</a>
1. <a href="#tips">Tips</a>
1. <a href="#debug">Debug</a>

<a name="what" />

## What does traction control do?
The acceleration of the wheel is monitored. When the acceleration exceeds what would normally be possible with traction, the motor enters traction control. This is possible because the free spin acceleration of the motor tends to be much higher than if the motor is loaded. 

When in traction control the current output to the motor is set to zero. When the output is reduced to zero the acceleration and ERPM of the motor follows a relatively predictable pattern that can be tracked to determine when we have regained traction. If the motor is completely in free spin, the acceleration will typically reverse as soon as the motor output stops, indicating a rapid deceleration. If this is the case, we can flag that it has occurred, then wait for the acceleration to change direction again. This would indicate that we have regained traction since another sign change would mean that the motor has be acted on by outside forces. 

However, this is not the only situation that can happen. If traction is lost but there is still some influence from the terrain, the motor acceleration may not reverse. In this case we wait for the the acceleration to reduce instead. Once it reduces below a certain threshold we can flag it and wait for our signal that traction has been regained. In this case that signal would be an increase in acceleration after it has reduced. Again, this indicates that the motor is acted on by outside forces and we have regained traction.

<a name="why" />

## What is beneficial about traction control?
* Limits free wheel spin while in the air
* Limits tire bite when landing
* Allows for a chance at recovery when losing traction while carving, uphills, and downhills.

<a name="limit" />

## What are the limits of traction control?
As a one wheeled, self-balancing board, there are naturally limits to how well traction control can work because traction is how the board balances. To regain traction after it is lost at speed requires a quick reaction from the rider. For instance, if you are pushing uphill and traction is lost the nose will still dip. It is up to the rider to shift their weight back and reduce demand. Or else the nose will continue to go down and when traction control ends the board will start again with a high demand and likely lose traction again. This is also true for downhill. If you are too heavy on the tail when traction is lost, there is not much of a chance of regaining it.

This method of traction control only works for a motor that is accelerating. When this is applied for high deceleration scenarios it causes the board to engage traction control when it should not like landing jumps and rocky terrain. For this reason, there is a separate behavior for braking (see Traction Braking).

<a name="parameters" />

## Parameters

### Start Condition (ERPM per ms)
This is the value that defines when the motor no longer has traction and should enter traction control. This is measured in ERPM/ms to represent the acceleration of the motor (change in speed over time). More powerful motors and batteries will likely require higher values to prevent nuisance trips when rapidly accelerating or surging. For 20s hypercore setups 29 works well.

### ERPM Filter Frequency (Hz)
It is necessary to filter the ERPM to maintain traction control over longer periods of time. Higher filter frequencies will make the start and end conditions more sensitive and slightly easier to trigger. Lower frequencies can provide a smoother start and prevent the board from exiting traction control early. Frequencies below 15 Hz are likely to cause a significant delay to the feature that is undesirable.

### ERPM Rate Limit (ERPM/ms)
Tracking ERPM is a separate variable that monitors the rider's longitudinal velocity. This ERPM is limited in the rate it can change by ERPM Rate Limit to better match the rider's velocity when the wheel slips.

### ERPM Exclusion Rate (ERPM/ms)
Tracking ERPM is a separate variable that monitors the rider's longitudinal velocity. This ERPM excludes rate changes that are larger than ERPM Exclusion Rate because this acceleration is likely from a wheel slip and should not be included in rider velocity.

### ERPM Margin (ERPM)
If the wheel is accelerating beyond Start Condition and the actual ERPM is greater than Tracking ERPM + ERPM Margin, traction control can engage.

### Transition Condition (ERPM per ms)
After the board enters traction control the current output goes to zero. This causes a rapid deceleration of the motor. This defines when the initial wheelslip that started traction control has ended. Now we can wait for the motor to receive acceleration from outside forces to indicate that traction has been regained. Values too low will cause traction control to end too late while values too high will leave too soon. As you raise this condition you should feel less tire bite and softer landings.

### End Condition (ERPM per ms)
This is the amount of acceleration the motor has to experience before exiting traction control. Values too high will leave traction control too late and values too low will leave traction control too soon. As you raise this condition you should feel less tire bite and softer landings.

### Hold Condition (ERPM per ms)
After a successful traction control there will be a hold period that prevents another traction control event. To exit the hold period the motor acceleration much be below the hold condition. Increasing this value will allow traction control to be more responsive but with some nuisance trips.

### Low ERPM Scaler (-)
At lower ERPM the motor is capable of high accelerations. For this reason we apply a scaler to the wheelslip start acceleration value. This value applies linearly, 100% at 0 ERPM to 0% at wheelslip scale ERPM.

### Scale ERPM (ERPM)
At lower ERPM the motor is capable of higher accelerations. For this reason we apply a scaler to the wheelslip start acceleration value. This value applies linearly, 100% at 0 ERPM to 0% at wheelslip scale ERPM.

<a name="tips" />

## Tips
* Current default tunes are for 20s hypercore motor.
* Larger motors are going to have different acceleration and deceleration profiles due to the weight of the hub and power of the motor.
* To check your Start Condition, first make sure Traction Braking feature is disabled. While balancing the board at a standstill, wobble the pads back and forth to mimic fast acceleration at low speed. If the board starts clicking and rapidly engaging traction control, increase Low ERPM Scaler until traction control no longer activates. Alternatively, reduce Low ERPM Scaler and repeat if necessary to see if it is too high.
* To further check you Start Condition, you will now want to accelerate as fast as you can. Using the Surge feature is helpful. If you are tripping the traction control when you shouldn't there are two things you can do. You can increase Scale ERPM. This will extend the influence of the Low ERPM Scaler to high ERPM's. You can also increase the Start Condition which will increase the required acceleration at all speeds.
* I find that the board could turn off at times when I was doing reverse skids (de-weighting and pushing the motor to reverse while moving forward). This is because my stop condition was too quick and easy. I changed to 500 ms and 200 ERPM (from 350ms 300 ERPM), but my front footpad is also custom so it may not be a problem for others.
* To get a feel for the behavior I recommend testing on grass. Acceleration and decelerate the board while de-weighting to break traction. Flight fins or similar make this easier since you can pull upward on the footpads also.
* End Conditions I have tested extensively:
  * Situation / Transition Condition / End Condition / Hold Condition 
  * Safest / 10 / 2 / 2
  * Also safe but a bit looser landing / 5 / 2 / 2
  * Better for tricks / 5 / 6 / 2
  * For 300ms+ air time / 5 / 15 / 2
* Higher balance loop hertz can allow for smoother and faster traction control reactions. I have tested up to 4992Hz on the Little FOCer 3.1/4.0.
 
<a name="debug" />

## Debug
<img src="https://github.com/user-attachments/assets/dd348622-6fb8-4099-9773-39846551e5ec" width="300" img align="right">

### Tracking ERPM
A live value of the tracking ERPM which is an indicator of the rider velocity.

### Tracking ERPM Start
The tracking ERPM when traction control was initiated.

### Actual ERPM Start
The actual ERPM when traction control is initiated.

### Actual ERPM Last
The actual ERPM a short time before traction control was lost.

### End Condition
This indicates the reason traction control ended. 

0 - Traction control did not end. The board shut off before it had a chance to. If this happened unintentionally you may want to check your End Conditions.

1 - Indicates the acceleration direction of the motor has changed enough to exit traction control.

2 - Indicates the acceleration magnitude of the motor has changed enough to exit traction control.

3 - If the wheel looses traction by spinning in the opposite direction as the longitudinal velocity, end traction control if it is spinning forward again.

4 - The board has exceeded the pitch angle limit.

5 - The traction control duration has exceeded the hard-coded 1 second time out.

6 - Traction braking has engaged.

### Last Duration

The total time the board was in traction control and outputting zero current.

### Wheelslip Count

The number of traction control engagements in the last 5 seconds. This is affected by Hold Condition.