<img src="https://github.com/user-attachments/assets/fbd439e4-d672-4d73-ac34-6fa34eb35fc6" width="500" img align="right">

# Safety Alerts

1. <a href="#what">Type of alerts</a>
1. <a href="#why">FOC tone alerts</a>
1. <a href="#parameters">Parameters</a>
1. <a href="#tips">Tips</a>

<a name="what" />

## Types of alerts
Alerts come in the form of FOC tones and board tiltback. FOC tones are sounds produced from the motor itself. No additional hardware is required. Board tiltback increases the pitch of the board so the nose is up, pushing the rider back. It is recommended that one or both alerts are used for each category.

<a name="why" />

## FOC Tone Alerts

**WARNING: FOC Tones are applied outside the VESC package, so the resulting current from the sum of throttle demand and FOC tones may exceed the Absolute Maximum Motor Current configured in the motor configuration. If this is triggered the VESC will fault and stability will be lost immediately. To avoid this the Absolute Maximum Motor Current should be set sufficiently high to avoid this fault. Testing with the Little Focer 3.1/4.0 at 150 max motor amps and 180 abs max motor amps did not yield any faults. Mosfets with a higher peak current may require a higher abs max.**

Of the FOC tone alerts, there are two main categories : FOC tones and FOC beeps. FOC tones are primary alerts that have individually configurable volume and note frequencies. FOC beeps have predetermined note frequencies and they all share one volume parameter.

* FOC Tones
  * Duty cycle above the alert duty cycle- Configurable volume and frequency
  * Current above the high current threshold- Configurable volume, frequency and duration.
* FOC Beeps
  * Footpad disengaged above 2000 ERPM - single pitch, continuous
  * Duty cycle within 10% of alert duty cycle- fast triple beep, ascending pitch, 10s repeat interval
  * High voltage - slow triple beep, ascending pitch, 5s repeat interval
  * Low voltage - slow triple beep, descending pitch, 30s repeat interval
  * High motor temp - slow triple beep, single pitch, 10s repeat interval
  * High FET temp - slow triple beep, single pitch, 10s repeat interval
  * FET/motor temp recovery, when 10 degrees below alert temperature- fast triple beep, ascending pitch, no repeat
  * Mid/Low Range Warnings - slow triple beep, descending pitch, no repeat
  * On write configuration - fast triple beep, single pitch (only when idle), no repeat
  * Idle beeper after 30 minutes- slow double beep, single pitch, 5 min repeat interval
  * Charged beep after the voltage levels out when charging- slow double beep, single pitch, 5 min repeat interval

<a name="parameters" />

## Parameters

### FOC Beeps
#### Enable FOC Beeps (-)
This enables all beeps listed above except for the footpad beep and the duty cycle beep.

#### Beep Volume (V)
This controls the volume for all beeps listed above.

#### Enable High Duty FOC Beep (-)
This enables a series of beeps when the duty cycle is within 10% of the alert duty.

#### Enable FOC Beep on Sensor Fault (-)
If the board is above 2,000 ERPM and the foot sensors are both disengaged this beep will sound continuously if enabled.

### High Current
#### Enable High Current FOC Tones (-)
This enables an FOC tone when the current is above the high current threshold minus the FOC Tone Current Margin. These settings are configured in the Tune Modifiers -> High Current section.

#### Tone Frequency (Hz)
This adjust the pitch of the high current tone.

#### Tone Volume (V)
This adjust the volume of the high current tone.

#### Tone Duration (s)
Limits the duration of the high current tone per activation.

### Duty Cycle
#### Alert Duty Cycle (%)
Identifies the duty cycle where tiltback and FOC tone start.

#### Enable High Duty FOC Tone (-)
This enables FOC tone when above the alert duty cycle.

#### Tone Frequency (Hz)
This adjust the pitch of the high current tone.

#### Tone Volume (V)
This adjust the volume of the high current tone.

#### Angle (degrees)
The board angle when the duty cycle is above the alert duty cycle

#### Speed (degrees per sec)
The speed that the board will adjust the pitch to achieve the angle above.

### High Voltage
#### High Voltage Threshold (V)
If the voltage is above this, FOC beep or tiltback.

#### Angle (degrees)
The board angle when the voltage is above the high voltage threshold

#### Speed (degrees per sec)
The speed that the board will adjust the pitch to achieve the angle above.

### Low Voltage
#### Low Voltage Threshold (V)
If the voltage is below this, FOC beep or tiltback.

#### Angle (degrees)
The board angle when the voltage is below the low voltage threshold

#### Speed (degrees per sec)
The speed that the board will adjust the pitch to achieve the angle above.

### High Temperature
#### Angle (degrees)
The board angle when the motor or FET temperatures are above start cutoff temperature in the motor configuration, Motor Cfg->General->Temperature

#### Speed (degrees per sec)
The speed that the board will adjust the pitch to achieve the angle above.

#### Reduced Range Threshold (V)
FOC beep will sound once when the voltage is below this threshold.

### Ancillary Voltage Warnings

#### Reduced Range Threshold (V)
FOC beep will sound once when the voltage is below this threshold.

#### Low Range Threshold (V)
FOC beep will sound once when the voltage is below this threshold.

### General Config
#### Return to Level Speed (degrees per sec)
If the board tilts back from an alert and the alert is cleared, the board will return to level at this speed.

<a name="tips" />

## Tips
* Ancillary voltage warnings will only sound once. If you use the write button on the VESC package this will reset and sound again.
* Beep on write only works when the board is not in run state because this would cause a sudden disengage.
* High temperature alerts will actually start 3 degrees below the temperature setpoints in the motor configuration.
* The idle tone will only sound during certain conditions. If the board is not charging and the app configuration is set to always on, always off, or toggle only, the idle beep will sound after 30 minutes. It will continue to sound until the board voltage drops 1 volt. If the app configuration is set to 
auto-off after X minutes/hours, the idle beep will only sound if the voltage has dropped 1 volt to indicate an unusual situation that requires attention. It will stop idle beep after dropping another 1 volt.
