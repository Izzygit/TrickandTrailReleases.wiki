<img src="https://github.com/Izzygit/TrickandTrailReleases/assets/126716104/13087f75-0efc-4c5b-9887-fb92d676e6d3" width="500" img align="right">

# Traction Braking
1. <a href="#what">What does traction braking do?</a>
1. <a href="#why">What is beneficial about traction control?</a>
1. <a href="#parameters">Parameters</a>
1. <a href="#tips">Tips</a>

<a name="what" />

## What does traction braking do?
A different current demand function is available in VESC that allows the motor to apply current without wheel spin. This is ideal for traction control while braking because with no wheel spin, traction cannot be lost. The problem is that sometimes the board needs wheel spin to actively balance the board. This features automatically detects when wheel spin is required to switch traction braking on and off.

<a name="why" />

## What is beneficial about traction control?
* Limits free wheel spin while in the air
* Limits tire bite when landing
* Prevents reverse wheel spin while riding steep downhills

<a name="parameters" />

## Parameters

### Start Delay (ms)
The conditions that allow traction braking must be maintained for this amount of time to enter traction braking. This prevents nuisance activations.

### End Delay (ms)
After traction braking ends this amount of time must be completed before entering traction braking again. This prevents the board from entering and exiting traction braking to often.

### Minimum Nose Down Angle (degrees)
If you only want traction braking to engage on downhill sections you can enter a minimum angle that will be required from the input remote. This works with sticky tilt to provide persistent traction braking. A negative number will allow traction braking when the board is nose up. 

### Minimum ERPM (ERPM)
Traction braking will not activate below this speed. This prevents rapid activations when traction braking is allowed but the board is stopped.

<a name="tips" />

## Tips
* If Minimum Nose Down Angle is set to 0 traction braking can always be active with no need for a remote.
 

