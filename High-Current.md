# High Current
1. <a href="#what">What does high current do?</a>
1. <a href="#why">What is beneficial about high current settings?</a>
1. <a href="#parameters">Parameters</a>
1. <a href="#tips">Tips</a>


<a name="what" />

## What does high current do?
The high current section in tune modifiers allows the user to set the maximum current curve of the motor. Since current is proportional to torque, this allows the controller to know when you have reach max motor torque and react accordingly. The behaviors tied to these settings are surge which will activate at the maximum current threshold and high current haptic buzz which will activate at the maximum current threshold minus a user configured margin. 

<a name="why" />

## What is beneficial about high current settings?
* Have a better sense of the boards limits.
* Prevent nose dives.
* Ride more aggressively.

<a name="parameters" />

## Parameters

### High Current Threshold, Low Duty (A)
This is the maximum current at low duty. If this value is too low surge will hit too hard, lifting the nose very quickly and typically making a click sound. If this value is too high surge will not engage. This value is primarily influenced by maximum motor current.

### High Current Threshold, High Duty (A)
This is the maximum current at maximum duty. If this value is too low surge will engage too easily as you increase speed. If this value is too high surge will not engage at higher speeds. This value is primarily influenced by maximum battery current.

### Duty to Start Current Scaling (%)
The controller will scale the high current threshold from the low duty value to the high duty value. It will start scaling above Duty to Start Current Scaling. If this value is too low it may be too easy to surge around this duty. If this value is too high is may be too hard to surge around this duty.

### High Current Minimum ERPM 
At lower speeds it is much easier to hit the high current threshold. This value can prevent surge and haptic buzz while doing tricks or slow uphill climbing.

### Haptic Buzz Current Margin (A)
If the motor current exceeds the maximum current threshold minus this current margin, then haptic buzz with engage. A larger value will give an earlier warning before the current limit is reached but may be a nuisance. A value too low may not go off before surge kicks in.

<a name="tips" />

## Tips

