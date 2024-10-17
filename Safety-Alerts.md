<img src="https://github.com/Izzygit/TrickandTrailReleases/assets/126716104/4c1724ed-5db2-4276-a9f6-7935d4461a87" width="500" img align="right">

# Safety Alerts

1. <a href="#what">Type of alerts</a>
1. <a href="#why">FOC tone alerts</a>
1. <a href="#parameters">Parameters</a>
1. <a href="#tips">Tips</a>

<a name="what" />

## Types of alerts
Alerts come in the form of FOC tones and board tiltback. FOC tones are notes produced from the motor itself. No additional hardware is required. Board tiltback increases the pitch of the board so the nose is up, pushing the rider back. It is recommended that one or both alerts are used for each category.

<a name="why" />

## FOC Tone Alerts

Of the FOC tone alerts, there are two main categories : FOC tones and FOC beeps. FOC tones are primary alerts that have individually configurable volume and note frequencies. FOC beeps have predetermined note frequencies and they all share one volume parameter.

* FOC Tones
  * Duty cycle above the tiltback duty cycle.
  * Current above the high current threshold.
* FOC Beeps
  * Footpad disengaged above 2000 ERPM - single continuous pitch
  * Duty cycle within 10% of tiltback duty cycle- fast triple beep, ascending pitch
  * High voltage - slow triple beep, ascending pitch
  * Low voltage - slow triple beep, descending pitch
  * High motor temp - slow triple beep, single pitch
  * High FETtemp - slow triple beep, single pitch
  * FET/motor temp recovery, when 10 degrees below tiltback temperature- fast triple beep, ascending pitch
  * Mid/Low Range Warnings - slow triple beep, descending pitch
  * On write configuration - fast triple beep, single pitch (only when idle)
  * Idle beeper after 30 minutes- slow double beep, single pitch
  * Charged beep after the voltage levels out when charging- slow double beep, single pitch

<figure><img src="https://github.com/Izzygit/TrickandTrailReleases/assets/126716104/3ed625c8-22ba-45df-9ce8-b78ef2fdd18f" width="500">

<em>Throttle curve from settings shown above.</em>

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
A Mahoney filter is the primary filter that modifies IMU values to be more stable and usable to control the board. Most of the Mahoney settings are in App Cfg->IMU, but this is the main factor that you will want to tune. 2.0 is the standard proportional factor. Values higher will make the IMU more sensitive and twitchy. Lower values can make the board reaction feel dampened and delayed. 

### Low Pass Pitch Filter (Hz)
A secondary filter applied to the pitch to mitigate board vibration. Higher values will more closely match the actual IMU pitch. Lower values will reduce vibration with very low values (less than 10 Hz) causing a noticeable decrease in responsiveness.

### Kalman Factor 1 (-)
A Kalman filter is the final pitch filter that will smooth out any remaining board vibration like a final polish. Factor 1 applies more weight to the pitch angle so that the filtered value will match the unfiltered pitch angle more closely. This factor acts with factor 2 and against factor 3.

### Kalman Factor 2 (-)
Factor 2 applies more weight to the pitch gyro so that the filtered value will match the unfiltered pitch angle more closely. This factor acts with factor 1 and against factor 3.

### Kalman Factor 3 (-)
Factor 3 applies uncertainty to the measured pitch angle and pitch gyro values. Higher values (in relative proportion to factor 1 and 2) will smooth board vibration but values too high will cause a noticeable delay in board reaction. This factor acts against factors 1 and 2.

<a name="tips" />

## Tips
* When initially setting up a custom curve it can be beneficial to start with a liner curve following something like kp 20. (i.e kp0=20, (.1, 2A), (.4, 8A), (.6, 12A), (1, 20A)... etc. Then the values can be raised and lowered empirically to get the right feel.
* Another method to set up a new custom curve is to start with just kp0 and one point. (i.e kp0=5, (3,135A)) After establishing where you would like the one point you can move it to Pitch 2 and insert a new point between that and kp0. Continue until you have your ideal curve.
* A spreadsheet is provided [here](https://github.com/Izzygit/TrickandTrailReleases/tree/main/tools) to help visualize and compare throttle curves. 
* If you specify a large current difference between two pitches that are very close together you can get board vibration. In the extreme this cannot be fixed. For instance, if you want 1A at 1 degrees and then 100A at 1.5 degrees. This is too sensitive and the high ramp rate will cause the board to pop back and forth between 1 and 1.5 degrees. In less extreme cases this can be smoothed by adjusting the pitch filter factor. Throttle curves with reasonable values will likely not need filtering.
