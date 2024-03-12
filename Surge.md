<img src="https://github.com/Izzygit/TrickandTrailReleases/assets/126716104/13087f75-0efc-4c5b-9887-fb92d676e6d3" width="500" img align="right">

# Surge
1. <a href="#what">What does surge do?</a>
1. <a href="#why">What is beneficial about surge?</a>
1. <a href="#parameters">Parameters</a>
1. <a href="#tips">Tips</a>


<a name="what" />

## What does surge do?
Surge is when the board gives you maximum motor output. The trigger to activate surge is very high motor current. When surge is activated it will push the nose up as quickly as possible and will end at a user configured pitch. Since surge is activated at the current thresholds set in Tune Modifiers->High Current.

<a name="why" />

## What is beneficial about surge?
* When trail riding, hitting objects can cause the nose to dip suddenly. Surge can react faster and harder than the normal control loop to keep you from nose diving.
* Activating surge on an uphill allows the user to know how much more acceleration is available before a nose dive
* Activating surge provides a fun boosty feeling.

<a name="parameters" />

## Parameters

### Surge Duty (%)
Added duty during surge

### Max Nose Lift (degrees)
Limits how high surge is allowed to lift the nose. Higher values provide more surge duration but can be less stable.

### Setpoint Margin (degrees)
If surge lifts the nose into a braking position, we do not want to brake at the end of surge. To prevent this, surge changes the setpoint at the end of the duration so that the board continues to accelerate forward. The setpoint margin is the difference between the pitch at the end of surge and the new setpoint.

### Return Speed
If surge lifts the nose, it will return to the original setpoint at this speed. Values too high will be unstable. Values too low will be too slow.

<a name="tips" />

## Tips

