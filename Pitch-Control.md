# Pitch Control
1. <a href="#what">How does pitch control work?</a>
1. <a href="#why">What is beneficial about surge?</a>
1. <a href="#parameters">Parameters</a>
1. <a href="#tips">Tips</a>


<a name="what" />

## How does pitch control work?
The pitch of the board is the primary throttle and brake control. A series of points consisting of increasing pitch angles and current demands are input by the user. This serves as the base current output for the board which is modified by several factors like kp rate and roll kp.

<a name="why" />

## What is benefit of controlling pitch in this way?

* Having an all proportional control loop improves how stable and repeatable the throttle and braking action feels.
* Lower current demand at lower pitch angle smooths out the ride and helps prevent free wheel spin. 
* Higher pitch angles and current demands are not limited by the settings at lower pitch angles.
* The ability to easily mimic popular Onewheel XR shapes like mission

<a name="parameters" />

## Parameters

### Kp0 (-)
This is the based kp that will apply from pitch angle 0 to Pitch 1. If this kp is larger than that calculated at Pitch 1 (i.e. Pitch 1 Current/ Pitch1), it will prioritize Pitch 1 Current over kp0. If nothing is set for kp0 or any other points, kp0 will default to 5.

### Pitch 1-6 (degrees)
These pitch angles have associated current demands. They must be increasing in value from #1 to #6. If not, it will only use those points up until they stop increasing and disregard the rest of the entries.

### Pitch 1-6 Current (A)
These are the current demands associated with Pitch 1-6. Together the Pitch and the Pitch Current form the throttle and braking curving. Similar to Pitch, the Pitch Current much be increasing from points #1 to #6, but it is not necessary to use all the points.

### Kp Rate (-)
Kp Rate is a proportional value that is applied to act opposite the pitch gyro. The pitch gyro monitors the rate that the pitch is changing. The Kp Rate is multiplied by the negative of the pitch gyro to add more stability to the board.

### Mahoney Kp (-)
A Mahoney filter is the primary filter that modifies IMU values to be more stable. 2.0 is the standard proportional factor. Values higher will make the IMU more sensitive and twitchy. Lower values can make the board reaction feel dampened and delayed. 

### Kalman Factor 1 (-)
A Kalman filter is a secondary filter that can be used to eliminate board vibration. Factor 1 applies more weight to the pitch angle so that the filtered value will match the unfiltered pitch angle more closely. This factor acts with factor 2 and against factor 3.

### Kalman Factor 2 (-)
A Kalman filter is a secondary filter that can be used to eliminate board vibration. Factor 2 applies more weight to the pitch gyro so that the filtered value will match the unfiltered pitch angle more closely. This factor acts with factor 1 and against factor 3.

### Kalman Factor 3 (-)
A Kalman filter is a secondary filter that can be used to eliminate board vibration. Factor 3 applies uncertainty to the measured pitch angle and pitch gyro values. Higher values will smooth board vibration but values too high will cause a noticeable delay in board reaction. This factor acts against factors 1 and 2.

<a name="tips" />

## Tips
* If you specify a large current difference between two pitches that are very close together you can get board vibration. In the extreme this cannot be fixed. For instance, if you want 1A at 1 degrees and then 100A at 1.5 degrees. This is too sensitive and the high ramp rate will cause the board to pop back and forth between 1 and 1.5 degrees. In less extreme cases this can be smoothed by adjusting the Kalman filter factors. Throttle curves with reasonable values will likely not need filtering.
* 