
![Screenshot from 2024-03-21 19-49-42](https://github.com/Izzygit/TrickandTrailReleases/assets/126716104/99055306-a75b-4030-94a7-b07bf9fe6ae0)
# Surge
1. <a href="#what">What does surge do?</a>
1. <a href="#why">What is beneficial about surge?</a>
1. <a href="#parameters">Parameters</a>
1. <a href="#tips">Tips</a>


<a name="what" />

## What does surge do?
Surge is when the board gives you maximum motor output. The trigger to activate surge is high motor current. When surge is activated it will push the nose up as quickly as possible and will end at a user configured pitch. Surge is activated at the current threshold set in Tune Modifiers->High Current.

<a name="why" />

## What is beneficial about surge?
* When trail riding, hitting objects can cause the nose to dip suddenly. Surge can react faster and harder than the normal control loop to keep you from nose diving.
* Activating surge uphill allows the user to know how much more acceleration is available before a nose dive
* Activating surge provides a fun boosty feeling.

<a name="parameters" />

## Parameters

### Surge Max Ramp Rate (%/s)
This value can limit how quickly duty cycle increases during surge. This may be helpful for more powerful boards. If this value is set high it will have not effect. If this value is set low the board reaction will be more like normal current control. The actual ramp rate that the motor will experience is subject to the duty cycle and the load.

### Max Nose Lift (degrees)
Limits how high surge is allowed to lift the nose. Higher values provide more surge duration but can be less stable.

### Setpoint Margin (degrees)
If surge lifts the nose into a braking position, we do not want to brake at the end of surge. To prevent this, surge changes the setpoint at the end of the duration so that the board continues to accelerate forward. The setpoint margin is the difference between the pitch at the end of surge and the new setpoint.

### Return Speed (deg/sec)
If surge lifts the nose, it will return to the original setpoint at this speed. Values too high will be unstable. Values too low will be too slow.

<a name="tips" />

## Tips
- If surge is kicking too hard and feels like it is throwing you off, your high current threshold may be too low. Go to the high current section to adjust your settings.
- If the high current settings are correct but surge is still too strong adjust the max ramp rate.
- Increasing max nose lift will allow for longer, more powerful surges but this can feel a bit unstable on low speed climbs. 
- If max nose lift is too low, surge may only engage for a short duration. In these cases sometimes the motor can make a click sound as it enters and exits surge quickly.
- Surge return speed is pretty flexible. I found that values that are too high (100deg/s) will feel a little jerky and unstable. If the value is too low you will generally feel it. It will take too long for the setpoint to settle after a surge.
