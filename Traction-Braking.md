# Traction Braking
1. <a href="#what">What does traction braking do?</a><img src="https://github.com/user-attachments/assets/ed4b2cf6-601a-4464-9f6a-d085218c375d" width="700" img align="right">
1. <a href="#why">What is beneficial about traction control?</a>
1. <a href="#parameters">Parameters</a>
1. <a href="#tips">Tips</a>
1. <a href="#debug">Debug</a>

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

### Minimum Nose Down Angle (degrees)
If you only want traction braking to engage on downhill sections you can enter a minimum angle that will be required from the input remote. This works with sticky tilt to provide persistent traction braking. A negative number will allow traction braking when the board is nose up. 

### Minimum ERPM (ERPM)
Traction braking will not activate below this speed. This prevents rapid activations when traction braking is allowed but the board is stopped.

### Off Delay (ms)
The amount of time that must past after the board receives the signal to turn off traction braking, before traction braking is deactivated. This provides smoother downhill traction control but can result in some motor crunching in very steep situations.

<a name="tips" />

## Tips
* If Minimum Nose Down Angle is set to 0 traction braking can always be active with no need for a remote.
 

<a name="debug" />

## Debug
<img src="https://github.com/user-attachments/assets/0e2eb2fe-7ff4-409f-8725-984edc4ab534" width="300" img align="right">

### Battery Current
Traction braking only engages during regenerative braking so battery current must be negative.

### Max Acceleration
Tracks the maximum acceleration during traction braking. Resets 5 seconds after no traction braking occurs.

### Min ERPM
Tracks the minimum ERPM during traction braking. Resets 5 seconds after no traction braking occurs.

### Max ERPM
Tracks the maximum ERPM during traction braking. Resets 5 seconds after no traction braking occurs.

### End Condition
Displays the last 5 reasons for traction braking to end. This will continuously scrolling from right to left. Resets 5 seconds after no traction braking occurs.

1 - Remote Pitch Angle 
2 - Battery Current 
3 - Minimum Duty 
4 - Vq-Iq 
5 - Minimum ERPM 
6 - IMU Position 
7 - Motor Current

### End Condition, 1s min
Displays the last 5 reasons for traction braking to end only if the duration of the activation was greater than 1 second. This will continuously scrolling from right to left. Resets 5 seconds after no traction braking occurs.

### Total Duration
Tracks the total time in traction braking. Resets 5 seconds after no traction braking occurs.