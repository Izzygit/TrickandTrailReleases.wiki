<img src="https://github.com/Izzygit/TrickandTrailReleases/assets/126716104/13087f75-0efc-4c5b-9887-fb92d676e6d3" width="500" img align="right">

# Surge
1. <a href="#what">What does surge do?</a>
1. <a href="#why">What is beneficial about surge?</a>
1. <a href="#parameters">Parameters</a>
1. <a href="#tips">Tips</a>


<a name="what" />

## What does surge do?
Surge is when the board gives you maximum motor output. The trigger to activate surge is very high motor current. When surge is activated it will push the nose up as quickly as possible and will end from a variety of conditions including pitch, current demand, and traction control.

<a name="why" />

## What is beneficial about surge?
* When trail riding, hitting objects can cause the nose to dip suddenly. Surge can react faster and harder than the normal control loop to keep you from nose diving.
* Surge can be activated purposefully to get over objects or curb nudge.
* Surge can be used at speed to feel how much extra duty is available. 
* Activating surge provides a fun boosty feeling.

<a name="parameters" />

## Parameters

### Start Current (A)
This is a flat amount of current that, if exceeded, will cause a surge. If this value is too low surge will hit too hard, lifting the nose very quickly and typically making a click sound. If this value is too high surge will not engage.

### Current Margin (A)
At high duty cycles the maximum current to the motor may be limited by the maximum battery current. In these cases we use the Current Margin to determine the start current for surge such that, Surge Start Current = Max Battery Amps / Duty Cycle + Current Margin. This value can be positive or negative but typically positive values will yield better results. If this value is too low surge will hit too hard, lifting the nose very quickly and typically making a click sound. If this value is too high surge will not engage.

### Start Time (s)
The current output to the motor is averaged over a time window to reliably determine if the start current condition is met. This variable controls the size of that time window. Lower values will surge more easily but may surge when not needed causing a motor click. Higher values can engage surge too late.

### Surge Cycle Min/Max (s)

The maximum amount of time that surge can be engaged, calculated based on the pitch at the start of surge. These variables allow for optimization of the surge duration but are not strictly necessary due to other conditions ending surge.

### Surge Period (s)
The minimum amount of time between each surge start. Should be greater than surge cycle. This will provide a delay between each surge.

### Setpoint Margin (degrees)
If surge lifts the nose into a braking position, we do not want to brake at the end of surge. To prevent this, surge changes the setpoint at the end of the duration so that the board continues to accelerate forward. The setpoint margin is the difference between the pitch at the end of surge and the new setpoint.

### Max Nose Lift (degrees)
Limits how high surge is allowed to lift the nose. Higher values provide more surge duration but can be less stable.

### Min ERPM 
The minimum ERPM required to surge. Useful if you do not want surge on low speed uphill but you do want surge at higher speeds.

### Return Speed
If surge lifts the nose, it will return to the original setpoint at this speed. Values too high will be unstable. Values too low will be too slow.

<a name="tips" />

## Tips

