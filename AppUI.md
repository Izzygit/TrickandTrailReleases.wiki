# AppUI
<img src="https://github.com/Izzygit/TrickandTrailReleases/assets/126716104/1f21b76c-3c26-4efa-8cc6-c64cba3b265f" width="500" img align="right">

## Board State

### State (-)
Indicates the board condition. Generally, informs you of the startup, running and fault conditions. Look at this if you are receiving push back to determine why.

### Switch State (-)
Indicates whether the front footpad switches are closed.

### ADC1 / ADC2 (V)
Reports the voltage that is passing through the front footpad switches.

### Last Beep Reason (-)
Displays the reason a beep is triggered whether or not the beeper is enabled.

### Voltage (V)
Indicates filtered battery voltage. This will show voltage dip when drawing current.

### Current (A)
Indicates battery current based on low pass filtered output from the controller.


## Tune

### Pitch (degrees)
Current pitch of the board as reported by the firmware. This includes filters in the App Cfg.

### Smooth Pitch (degrees)
Current pitch of the board as reported by the VESC package. This includes additional filters found in TNT Cfg-> Acceleration

### Base Pitch Kp (-)
This is defined by the current and pitch points entered in TNT Cfg-> Acceleration. This value is the equivalent proportional gain value (kp) that is multiplied by the pitch to produce the base current demand.

### Stability Kp (-)
This value is applied in addition to the Base Pitch Kp based on speed or throttle stability. Use this value to help tune TNT Cfg-> Tune Modifiers-> Dynamic Stability. 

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


## Wheelslip Debug 

### Start ERPM Factor
Indicates the factor that is multiplied by the start acceleration to determine if traction is lost. This is defined by Wheelslip Scale Acceleration and Wheelslip Scale ERPM in TNT Cfg->Tune Modifiers-> Traction Control. If traction control is causing nuisance trips during fast acceleration at low ERPM, Wheelslip Scale Accleration and ERPM can be increased. If traction control is not acting fast enough at low ERPM they can be lowered.

### Wheelslip Start Acceleration
This is the acceleration detected by the controller that initiates traction control. The minimum threshold is defined by Wheelslip Start Acceleration in in TNT Cfg->Tune Modifiers-> Traction Control.

### Wheelslip ERPM
The ERPM when traction control is initiated.

### Wheelslip Last ERPM
The ERPM about 300ms before traction control was lost.

### Wheelslip Debug/Last
This is indicates the reason traction control ended. 

6666 - Indicates you have just completed a drop so we don't want to stay in traction control.

5000 - Error. 500ms time out. There is a problem. For some reason the board could not detect an end to traction control. You may consider setting the parameters back to defaults.

1800 - Fault. Acceleration will often reverse after entering traction control. If this behavior does not act as expected it will time out at 180ms.This can occur is some situations even with correct parameters. 

2000 - Fault. Acceleration should reduce once traction control is engaged. If it does not, time out at 200ms. This is not a common scenario. If this is happening often check your parameters, in particular Wheelslip Acceleration End and Wheelslip Margin.

2222 - Normal reduction in acceleration has occurred.

'### (a number with 2 or 3 digits) - Normal reversal of acceleration after entering traction control. The number indicated is the acceleration that resulted after traction control was engaged.

3333 - Normal directional change of the wheel has occurred to exit traction control.

### Wheelslip End Acceleration
This is the acceleration at the end of the traction control cycle.


## Surge Debug 

### Surge Start Current (A)
The average current value that initiated surge

### Start Proportional  (°)
The difference between the setpoint and the pitch at the start of surge.

### Calc'd Surge Cycle (s)
The calculated duration of the surge based on the starting pitch.

### Surge End Pitch (°)
The pitch angle at the end of surge.

### Surge End Setpoint (°)
Calculated setpoint at the end of surge.
                    
### Surge End Trigger (°)
Reason surge ended. Usually due to pitch angle.

111- Indicates that surge ended due to surge cycle duration.

222- Indicates that traction control ended surge.

### Last Surge Duration (s)
Reports the duration of the last surge. 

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