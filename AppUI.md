# AppUI
<img src="https://github.com/user-attachments/assets/6b81d733-a3bd-4cff-8e01-2cec90888e52" width="500" img align="right">

## Board State

### State (-)
#### DISABLED
The package is disabled in the specs tab
#### STARTUP
Board has just been turned on and is ready to go.
#### READY
The board has just been disengaged and is ready to start again. When in the ready state the board will also display last disengage reason: 
PITCH, ROLL, HALF SWITCH, FULL SWITCH, QUICKSTOP
#### RUNNING
Running under normal operation. When in the running state the board will also display the setpoint adjustment current in progress if any: CENTERING, HIGH DUTY, HIGH VOLTAGE, LOW VOLTAGE, HIGH TEMP.
#### WHEELSLIP
If traction loss occurs in the running state it will be displayed whether or not traction control is engaged.

### Switch State (-)
Indicates whether the front footpad switches are closed. Off, Half, or On.

### ADC1 / ADC2 (V)
Reports the voltage that is passing through the front footpad switches.

### Last Beep Reason (-)
Displays the reason a beep is triggered whether or not the beeper is enabled. Includes: Low Voltage Alert, High Voltage Alert, High FET Temp, High Motor Temp, High Current Beep, Duty Cycle Beep, Foot Sensors, Low Battery, Board Idle, High Current Tone, Duty Cycle Tone, Mid Range Warning, Low Range Warning, FET Temp Recovery, Motor Temp Recovery, Charge Complete.

### Voltage (V)
Indicates filtered battery voltage. This will show voltage dips when drawing current.

### Current (A)
Indicates battery current based on low pass filtered output from the controller.


## Tune Modifiers
This is a section to view the basic function of major tune modifiers to see if they are acting.

### Remote Input (%)
View the output of the remote as it is read by the package.

### Setpoint (degrees)
Any modification to the board level will be displayed here including remote input and tiltback warnings.

### Last Wheelslip Time (hh:mm:ss)
Used to confirm the function of traction control.
### Last Surge Time (hh:mm:ss)
Used to confirm the function of surge.
### Last Traction Brake (hh:mm:ss)
Used to confirm the function of traction braking.

### Stability Rate Kp (-)
This value is applied in addition to the Pitch Rate Kp based on speed or throttle stability. Use this value to help tune TNT Cfg-> Tune Modifiers-> Dynamic Stability. 

### Roll (degrees)
Current roll of the board as reported by the firmware. This includes filters in the App Cfg.

### Roll Kp (-)
The roll kp increases the current demand such that (1 + roll kp) * base current demand = final current demand. To tune this value go to TNT Cfg-> Roll.


## Tune Modifiers

### Remote Input
Reports the current throttle value. If this is not reporting correctly you may have to re configure your remote on the App Cfg.

### Setpoint
The current setpoint that the board is controlling to. Zero degrees by default. 

### RemoteTilt Setpoint
The current setpoint that the remote is making the board control to. Configure this in TNT Cfg->Ride Tiltback.

### Relative Stability
This value varies from 0 to 100% based on the entries in TNT Cfg-> Tune Modifiers-> Dynamic Stability. 

### Last Surge Time (s)
Reports the seconds since the last surge occurred.

### Last Wheelslip Time (s) 
Reports the seconds since the last time traction was lost.

## Trip Debug
This debug corrects the RT data averages considering ride time vs. time the board is on but at rest.

### Ride Time (min)
Time the board is in the running state.

### Rest Time (min)
Time the board is in startup or fault state.

### Speed Avg (mph)
Corrected average speed for ride time only.

### Current Avg (A)
Corrected average current for ride time only.

### Power Avg (W)
Corrected average power for ride time only.

### Efficiency (Wh/mi)
Same efficiency displayed on RT data located here for convenience.

## Debug
Several debug sections are available, one at a time, enabled on the Specs tab. These include Tune, Traction Control, Traction Braking, Surge, and Yaw. Please refer to the individual feature sections in the wiki for more detail.