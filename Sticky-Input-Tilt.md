# Sticky Input Tilt
1. <a href="#what">What does sticky tilt do?</a>
1. <a href="#why">What is beneficial about sticky tilt?</a>
1. <a href="#how">How does stick tilt work?</a>
1. <a href="#parameters">Parameters</a>
1. <a href="#tips">Tips</a>


<a name="what" />

## What does sticky tilt do?
This feature allows you to use your remote to set two persistent nose up and nose down angles. To reset the angle to zero you just push your throttle in the opposite direction for a moment.

<a name="why" />

## What is beneficial about sticky tilt?
* During long climbs or descents board angle is locked in to the appropriate value.
* More precise and controlled angle adjustments on single track than if you were to try to hold the throttle in position.
* Repeated sticky tilt values allows body position and muscle memory to become more ingrained.
* Integrated logic to prevent user error causing nose dives and tail dives on steep terrain.


<a name="how" />

## How does sticky tilt work?
Sticky tilt engages as the throttle reaches the center position after a throttle action. This allows you to flick the throttle in the direction you want to tilt. Pushing the throttle in the opposite direction of the sticky tilt value will disengage sticky tilt.

There is a second sticky value that is higher than the first. When sticky tilt is engaged at the first value you can flick the throttle in the direction of the sticky tilt value to move it to the second value and visa versa. Moving the throttle in the opposite direction will still end sticky tilt no matter which value you are at.

Sticky tilt will not switch values if the motor is pulling more battery amps than the hold current specifies, and you are at the higher sticky tilt value. This helps to avoid nose dives and tail dives from user error.

If the throttle reaches max while pushing it in the direction of sticky tilt value, it will not switch sticky tilt values. This means that if you are going downhill at sticky value 6.0, and you want to throttle to max (i.e. 10) for a quick drop, you will then return to 6.0 when you throttle down, and not switch to 3.0.

Sticky tilt is persistent when you disengage and re-engage the board. I added this feature because it can be difficult to start back up after falling on a steep grade. Input tilt will not be persistent for any values other than the sticky tilt values. Input tilt will not be persistent if your remote turns off or loses communication.

<a name="parameters" />

## Parameters

### Enable Sticky Tilt
Turns on and off sticky tilt.

### Sticky Tilt Value 1 (degrees)
Low value that will stick first when sticky tilt is activated.

### Sticky Tilt Value 2 (degrees)
A second sticky tilt value that will only engage after the first value has been activated.

### Sticky Tilt Hold Current
If the current is above this value and sticky tilt value 2 is engaged, it will not switch to value 1 to avoid a tail/nosedive.

<a name="tips" />

## Tips