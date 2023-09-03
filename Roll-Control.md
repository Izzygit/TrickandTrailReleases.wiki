<img src="https://github.com/Izzygit/TrickandTrailReleases/assets/126716104/587f4952-dd32-4a05-96d9-4c7cfbaa6c87" width="500" img align="right">

# Roll Control

1. <a href="#what">How does roll control work?</a>
1. <a href="#why">What is beneficial about roll control?</a>
1. <a href="#parameters">Parameters</a>
1. <a href="#tips">Tips</a>

<a name="what" />

## How does roll control work?
There is a similar control curve for roll like the one for pitch. The curve however serves to modify the current demand from our pitch throttle curve. In this way it can increase or decrease current demand as the roll of the board increases. 

<a name="why" />

## What is benefit of controlling roll in this way?
* When carving the board typically takes a longer path around the rides center of mass. This means it must travel faster than if it was travelling in a straight line. Roll control automatically compensates by increasing current demand so the rider does not have to nose down further when carving.
* When performing 180's the rider can sometimes find themselves off center. The roll control allows the board to boost, whip around, and let the rider to recover.
* Low ERPM scaling allows for increased maneuverability at low speeds while not effecting high speed stability.

<a name="parameters" />

## Parameters

### Accelerating vs. Braking
Because we always want the board to accelerate into a roll, different behaviors are required for accelerating vs. braking. Braking requires the Roll Kp to act against the current demand to reduce braking force. As such braking kp values should typically be lower than accelerating values. Care should be taken with high braking roll kp since a kp of 1 can technically remove all current demand and should be avoided.

### Roll Kp 1-3 (-)
These kp values modify the current demand on a percentage basis. (i.e. 0.5 roll kp while accelerating will modify 10A output to 15A). Each roll kp is applied at its associated roll angle. Kp's are scaled linearly between angles. (i.e. kp of 0.5 will be produced at the angle halfway between kp1=0 and kp2=1. Kp values must be increasing or they will be disregarded.

### Roll Kp Angle 1-3 (degrees)
These are the roll angles associated with the roll kp values. Roll angles must be increasing or they will be disregarded.

### Roll Kp High ERPM Scale (ERPM)
The calculated roll kp value will be increased by the roll kp scaler at ERPM's below this value. The roll kp scaler is scaled linearly from it's maximum value at the low ERPM scale to zero at the high ERPM scale.

### Roll Kp Low ERPM Scale (ERPM)
Below this value to zero ERPM the roll kp scaler will increase the roll kp by its maximum value. Between the high ERPM scale and the low ERPM scale the roll kp scaler is scaled linearly from it's maximum value at the low ERPM scale to zero at the high ERPM scale.

### Roll Kp Maximum Scaler (%)
The maximum scale that the roll kp will be increased by at low speed. (i.e. a 300% scaler will increase roll kp by a factor of 4)


<a name="tips" />

## Tips
* A roll kp 1 of 0 allows for a smooth ramp to roll kp 2
* Higher and more abrupt roll kp's are going to feel more race-like and are better for street riding but can feel like they are over-turning you on dirt.
* If the board feels very icey and loose your roll kp's might be too high.
* Be very careful with high braking roll kp as a value of 1 can completely remove braking current.
* If the board is feeling kind of stale and not playful enough increase you roll kp at high pitch angles (i.e. 15+ degrees).
* Roll kp's can effect board vibration and high values might require your to tune the pitch kalman filter.


