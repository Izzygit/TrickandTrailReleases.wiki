
![Screenshot from 2024-03-21 19-49-42](https://github.com/Izzygit/TrickandTrailReleases/assets/126716104/59e706f6-8b3f-4004-a53b-309ba1cb5197)

# High Current
1. <a href="#what">What does high current do?</a>
1. <a href="#why">What is beneficial about high current settings?</a>
1. <a href="#parameters">Parameters</a>
1. <a href="#tips">Tips</a>


<a name="what" />

## What does high current do?
The high current section in tune modifiers allows the user to set the maximum current curve of the motor. Since current is proportional to torque, this allows the controller to know when you have reach max motor torque and react accordingly. The behaviors tied to these settings are surge which will activate at the maximum current threshold and high current haptic buzz which will activate at the maximum current threshold minus a user configured margin. 

<a name="why" />

## What is beneficial about high current settings?
* Have a better sense of the boards limits.
* Prevent nose dives.
* Ride more aggressively.

<a name="parameters" />

## Parameters

### High Current Threshold, Low Duty (A)
This is the maximum current at low duty. If this value is too low surge will hit too hard, lifting the nose very quickly and typically making a click sound. If this value is too high surge will not engage. This value is primarily influenced by maximum motor current.

### High Current Threshold, High Duty (A)
This is the maximum current at maximum duty. If this value is too low surge will engage too easily as you increase speed. If this value is too high surge will not engage at higher speeds. This value is primarily influenced by maximum battery current.

### Duty to Start Current Scaling (%)
The controller will scale the high current threshold from the low duty value to the high duty value. It will start scaling above Duty to Start Current Scaling. If this value is too low it may be too easy to surge around this duty. If this value is too high is may be too hard to surge around this duty.

### High Current Minimum ERPM 
At lower speeds it is much easier to hit the high current threshold. This value can prevent surge and haptic buzz while doing tricks or slow uphill climbing.

### Haptic Buzz Current Margin (A)
If the motor current exceeds the maximum current threshold minus this current margin, then haptic buzz with engage. A larger value will give an earlier warning before the current limit is reached but may be a nuisance. A value too low may not go off before surge kicks in.

<a name="tips" />

## Tips
In order to identify where we want the board to haptic buzz and surge, we define the maximum current of the motor. The current is proportional to the torque of the motor and the duty is proportional to the speed. The max current of the motor is defined by your board setup. The default settings are for a Hypercore motor with 150A of peak motor current and 30A of battery current. Because we are limited by our 30A battery current, the maximum motor current will decrease with increased duty to create the curve below, where the majority of motor operation occurs under the curve.

![fp2w9dxwebpc1](https://github.com/Izzygit/TrickandTrailReleases/assets/126716104/c587ecf8-2950-4d27-9c29-c640035e5ec8)

High current curve for Hypercore 150A peak, 30A battery.

We define this curve as our surge threshold because once we reach the torque limit we want to push max motor output to prevent a nose dive. Surge will end once the nose lifts. We want haptic buzz to occur some margin below the surge threshold to warn us that we are approaching max torque. This creates a plot that looks like this. This includes a region at high duty where the board will not surge because you are pushing top speed as well as a user configurable low ERPM where haptic buzz and surge will not occur.

![un15mduzfbpc1](https://github.com/Izzygit/TrickandTrailReleases/assets/126716104/2c270d06-c668-4180-9d44-d30b2c9ee1e5)

Haptic Buzz and Surge settings.

Here are a couple examples:

![sp5ui522hbpc1](https://github.com/Izzygit/TrickandTrailReleases/assets/126716104/cc967818-19c6-4dd8-bc0b-f61364413129)

Example 1:

1. You are traveling uphill with the motor operating in the normal operation region represented by point 1.

1. You lightly push the nose down until haptic buzz occurs at point 2

1. Knowing where haptic buzz occurs you can climb the hill faster, point 3.

![3nal5in8hbpc1](https://github.com/Izzygit/TrickandTrailReleases/assets/126716104/2b3c6681-1e1c-4f82-850a-904d37f7f89a)

Example 2:

1. You are traveling uphill with the motor operating in the normal operation region represented by point 1

1. You push the nose down hard and surge engages at point 2.

1. As the motor surges, current and duty advance along the maximum current curve to point 3. The magnitude of the vector from 2 to 3 is proportional to how long you can hold the nose down and the load on the motor.

1. As surge ends we settle at a slightly higher speed at point 4.

Definitions:

Surge- When the controller changes from current control mode to duty cycle control mode and ramps to maximum motor power. Surge ends when the nose lifts to a certain angle.

High Current Haptic Buzz- Instant alert that you are approaching the maximum motor current.

Surge Threshold- Corresponds to the maximum current of the motor/esc/battery configuration. Above this threshold the board will surge. This is influenced by the peak motor current at low duty cycles and matches the max battery current at max duty cycle.

Haptic Buzz Threshold- Defined by a margin below the surge threshold (default 10A). Above this threshold the board will haptic buzz.

Minmum ERPM- We define a minimum ERPM where surge and haptic buzz won't activate. This is beneficial for very low speed climbs, tricks and rapid changes in direction. 1500 ERPM by default.

Max Surge Duty Cycle for Surge- The max duty cycle above which surge is not allowed is 80%. This is so the board does not surge when pushing top speed.

Haptic Buzz Period - A time limit that can be set on haptic buzz so it is not continuous (default 0.3s)
