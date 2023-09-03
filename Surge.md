<img src="https://github.com/Izzygit/TrickandTrailReleases/assets/126716104/13087f75-0efc-4c5b-9887-fb92d676e6d3" width="500" img align="right">

# Surge
1. <a href="#what">What does surge do?</a>
1. <a href="#why">What is beneficial about surge?</a>
1. <a href="#parameters">Parameters</a>
1. <a href="#tips">Tips</a>


<a name="what" />

## What does surge do?
Surge is when the board gives you maximum motor output. The trigger to activate surge is a quick nose dip (pitch differential). When surge is activated it will push the nose up as quickly as possible and will end from a variety of conditions including pitch, current demand, and traction control.

<a name="why" />

## What is beneficial about surge?
* When trail riding, hitting objects can cause the nose to dip suddenly. Surge can react faster and harder than the normal control loop to keep you from nose diving.
* Surge can be activated purposefully to get over objects or curb nudge.
* Surge can be used at speed to feel how much extra duty is available. 
* Activating surge provides a fun boosty feeling.

<a name="parameters" />

## Parameters

### Start Angle Speed (degrees/s)
This is the nose dip speed that can initiate surge. Lower speeds allow for surge to be initiated more easily. Higher values will require more effort to surge. This has a relatively low level of importance because the actual angle speed can vary quite a bit. We just need a reasonable boundary between normal nose dipping and nose dipping that causes surge. 

### Differential Limit (degrees)
This is the cumulative pitch required at the Start Angle Speed to initiate surge. This has a high level of importance because it will affect the sensitivity of the surge trigger. A small value can cause nuisance trips in bumpy conditions or initiate the surge too early. A large value will make it hard to surge.

### Current Margin (-)
During surge the control loop is still running and reports the current demand but this demand is not used. As the pitch returns to the setpoint, this current demand naturally reduces. If it is reduced to less than the surge current (maximum continuous current), the surge cycle ends and normal control can resume.

In addition, the Current Margin is applied to the surge current when compared to the control loop demand so that we can end surge later. For example, the surge current is 55A, our pitch is traveling back to setpoint and now demanding 30A. Our surge margin is 1.5. If 30A < 55A / 1.5, we will leave surge. This is true so we will leave surge. In this example, a surge margin of 1.0 would leave surge earlier and at a higher pitch angle and higher current demand.

You will also notice that since this is tied to the control loop, your tuning will affect how soon surge ends. Low proportional factors of 10 will leave surge earlier (at higher pitch angles) and may require higher Current Margin to get the surge cycle you want. On the other hand, high proportional factors like 25 will leave surge at much lower pitch angles and have a higher chance of overshooting at high Current Margin.

The minimum recommended value for current margin is 1. Lower values will leave surge early and less than 1 could have negative consequences. High values will leave surge later. This provides more power but could “over-surge” which causes the pitch to overshoot the setpoint. Once surge ends the board can abruptly brake, which causes the board to feel stiff. This has a high level of importance since it is the main condition that ends surge. 

### Surge Period (s)
The minimum amount of time between each surge start. Should be greater than surge cycle. The closer the period is to the surge cycle the greater the risk of instability and loss of control. This has a high level of importance since this will provide a delay between surge cycles.

### Surge Cycle (s)

The maximum amount of time that surge can be engaged. Lower values can give less power. Higher values can cause issues in extreme situations. This has a low level of importance since one of the fault conditions will usually end the surge cycle early.

<a name="tips" />

## Tips
* If the board is clicking and the surge duration on the APPUI page is <0.030s your start conditions are too sensitive. Try increasing the start angle speed or differential limit.
* Surge is too aggressive. Lower the current margin.
* To practice surging or just trying to activate it to get it tuned, I recommend focusing on lifting the tail rather than pushing down on the nose.
* To get the most out of your surge you have to practice committing your weight to the front footpad so it lifts slower.
* Take care when surging at low battery. It can have less power than you expect.

