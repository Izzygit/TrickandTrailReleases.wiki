<img src="https://github.com/user-attachments/assets/e0a04e93-0249-47e5-8cd7-ea276f72ffa7" width="500" img align="right">

# Yaw

1. <a href="#what">How does yaw control work?</a>
1. <a href="#why">What is beneficial about yaw control?</a>
1. <a href="#parameters">Parameters</a>
1. <a href="#tips">Tips</a>

<a name="what" />

## How does yaw control work?
There is a similar control curve for yaw like the one for pitch and roll. The yaw curve serves to modify the current demand from our pitch throttle curve. In this way it can increase or decrease current demand as the yaw of the board increases. 

Yaw differs from pitch and roll in that pitch and roll are static positions. Yaw angle is in relation to the previous position. For this reason, yaw is measured in degrees per second instead of just degrees.

<a name="why" />

## What is benefit of controlling yaw in this way?
* Yaw acts the strongest when initiating a turn or carve with the board. It can also be felt in between carves, where roll acts the hardest at the apex of the carve, yaw acts the hardest when transitioning from side to side between carves. 
* A little yaw gain goes a long way to making the board feel more agile and sporty.

<a name="parameters" />

## Parameters

### Accelerating vs. Braking
Because we always want the board to accelerate into yaw, different behaviors are required for accelerating vs. braking. Braking requires the Yaw Kp to act against the current demand to reduce braking force. As such braking kp values should typically be lower than accelerating values. Care should be taken with high braking yaw kp since a kp of 1 can technically remove all current demand and should be avoided.

### Yaw Rate Kp (-)
This is a proportional gain applied to the yaw component of the gyro. Higher values will increase the board stiffness when yaw is applied, making carving feel more springy. A values of 1 produces the original gyro behavior from package versions before 1.6. A value of zero removes yaw stiffness.

### Yaw Kp 1-3 (-)
These kp values modify the current demand on a percentage basis. (i.e. 0.5 yaw kp while accelerating will modify 10A output to 15A). Each yaw kp is applied at its associated yaw angle. Kp's are scaled linearly between angles. (i.e. kp of 0.5 will be produced at the angle halfway between kp1=0 and kp2=1. Kp values must be increasing or they will be disregarded.

### Yaw Kp Angle 1-3 (degrees/sec)
These are the yaw angles associated with the yaw kp values. Yaw angles must be increasing or they will be disregarded.

### Yaw Kp Minimum ERPM (ERPM)
Below this speed yaw gain will not act. 

<a name="tips" />

## Tips
* A yaw kp 1 of 0 allows for a smooth ramp to yaw kp 2
* Higher and more abrupt yaw kp's are going to feel more race-like and are better for street riding but can feel like they are over-turning you on dirt.
* If the board feels very icey and loose your yaw kp's might be too high.
* Be very careful with high braking yaw kp as a value of 1 can completely remove braking current.
* If the board is feeling kind of stale and not playful enough increase you yaw kp at high pitch angles (i.e. 15+ degrees).
* Yaw kp's can effect board vibration and high values might require your to tune the pitch kalman filter.

## Debug
<img src="https://github.com/user-attachments/assets/acf7f2e4-6de8-4d3d-af7a-05535f4171b7" width="300" img align="right">

### Yaw Angle (degrees)
The current yaw angle.

### ERPM Scaler (-)
Speed scaler, currently only reads as 0 when under minimum ERPM and 1 when over.

### Yaw Change (degrees/s)
The current yaw change detected. This is the value that will affect the strength of the yaw reaction. 

### Maximum Yaw Change (degree/s)
This is the maximum yaw change measured since the board was last disengaged. Use this to tune your Yaw section and understand how hard you apply yaw to the board.

### Yaw Kp (-)
This is the gain determined from the Yaw section and the current yaw change. Changing the Yaw section will affect this.

### Maximum Yaw Kp (-)
This is the maximum yaw kp produced since the board was last disengaged. Use this to tune your Yaw section and determine the appropriate kp for the ride feel you want.