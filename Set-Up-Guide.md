# Trick and Trail Setup Guide
## Preface: 
My goal with this package is to provide the user the ability to tune the board in a more advanced way, but this comes with drawbacks. It is possible to make a Pitch tune that is not ridable. For instance, if you allow max motor current at a very shallow angle, like .5 degree pitch angle, it’s going to be way too sensitive. Similarly, if you tune 20A at .5 degree pitch and 100A at 1 degree, the slope of this throttle curve will be too steep. 

The result will generally be board vibration. This is when the board bounces back and forth between over and under reacting at a fast rate. Not particularly dangerous but annoying. You will be able to filter out vibration but you should be aware that it could happen and why.

## Loading
1. Load up the VESC package. Go to Packages, Update Archive, and install the package.
1. You may have to disconnect and reconnect to load the new custom config.
1. Check the Safety Alerts, Startup, Stop, and Specs and change the settings as needed. 
    * In particular, check the High/Low Voltage Threshold, Ancillary Voltage Thresholds and the Loop Hertz on the Specs tab to make sure they are compatible with your board.
1. Good practice with new code is to start the board with your hands first by pushing the footpads with either hand to level and start it. Give it a little acceleration in either direction. It should not be jittery or jumpy.
        
## Pitch Tune
1. Go to Specs and activate the Tune Debug values. This will show appropriate information on the AppUI screen for this activity.
1. Try the default tune first. The default tune is loose close to the setpoint but tightens quickly at higher pitch angles. 
1. Mess around with the tune at low speeds to get it where you like it in TNT Cfg -> Acceleration. We will do higher speeds in the next steps.
    * The tune that is default only uses Kp0 and 3 points. Even though there are 6 points, most tunes can be defined with fewer points.
    * I find that keeping Kp0 and Pitch 1 Current low is more like the XR’s mission. It also prevents the board from being jittery on challenging downhill sections.
    * For a street tune you may want the tune to be tighter close to the setpoint. 
    * For a trick tune you may want it to be looser at higher pitch angles.
    * To make it stiffer close to the set point increase Kp0 and Pitch 1 Current. Pitch 1 Current will have more influence than Kp0.
    * To make it looser close to the set point you can decrease Kp0 and Pitch 1 Current. If they are already low you can increase Pitch 1 Angle.
    * Pitch 2 and pitch 2 current on the default tune will have a large effect on how tight the tune feels for medium demand riding. Try increasing pitch 2 current to feel the effect.
    * Pitch 3 and pitch 3 current on the default tune will effect higher demand applications. I like to set this to my motors max amps then change pitch 3 as needed.
    * If there is too much current increase over a short pitch distance, this will create board vibration. Smoother current demand curves are less likely to create vibration. More on tuning out vibration below.
1. Test the pitch tune under higher load to see if there is vibration.  Something like uphill grass is good or accelerating flat out on grass. 
    * If there is vibration decrease the Low Pass Pitch Filter, 0.5 Hz at a time, until you feel that the board is smooth. Around 15-20Hz works for me on a 832Hz balance loop. You may consider a higher value for 1000Hz loop like 20-25Hz.
    * If the pitch filter Hz gets below 10, you will likely start to feel the affects of lower responsiveness
    * To test response I recommend a hard brake. The tail should not spring back up and bounce around. That is overshoot from too much filtering.
1. Try increasing and decreasing your Kp Rate. This will feel like board stiffness. Doing some bonks can reveal the effect of kp rate pretty well.
1. Once you have tuned the low pass filter you may find that the board can still exhibit a low frequency vibration. This feels like a bit of jerkiness in the motor but not as noticeable of often as high frequency vibration. We will smooth this out with Kalman factors 1-3 as a final polish to our tune. I suggest you continue to test on grass.
    * In general, Kalman Factor 2 can be kept at zero. This factor applies more weight to the IMU gyro. I have not found this factor to be particularly helpful but I kept it in to provide the user the option to test it out.
    * Kalman Factor 1 applies more weight to the IMU pitch. Higher factors will match the actual IMU pitch with minimal filtering. This can can cause vibration. Reducing this factor can remove vibration. 
    * Kalman Factor 3 applies more uncertainty to the measured pitch. Higher values to factor 3 will filter the pitch more aggressively. Values too high will cause a significant delay in response. 
    * In general, factors 1 and 3 should be kept in relative proportion. If Factor 3 becomes too large compared to factor 1 the board response will be delayed. 
    * There is a large range that can be applied to Kalman factors. I have found that the magnitude of the factors can have some effect, but they should still stay within relative proportions. For instance factor1=10, factor2=0, factor3=0.5 will have a similar effect as factor1=1000, factor2=0, factor3=50. 
1. Once satisfied with the pitch tune, move on to the roll tune.

## Dynamic Stability
1. Go to Tune Modifiers->Dynamic Stability.
1. Dynamic stability increases the strength of your pitch tune based on speed.
1. Increase and decrease Pitch Rate and Pitch Current Max Stability and ride between 5-20 mph to feel the difference.
1. Increase and decrease the ERPM limits as needed so the max stability rate kicks in at the speed you would like.
1. Increase and decrease the ramp rates as needed so board is responsive but it should not feel like the nose is lifting or lowering when changing speeds. If that is the case reduce the ramp rate.

## Roll Tune
1. Go to Specs and activate the Tune Debug values. This will show appropriate information on the AppUI screen for this activity.
1. Carve around to see how the default tune feels. Downhill is the best to test braking roll. Increase and decrease the factors as you see fit. Observe active Roll Kp on the APPUI page.
1. To make the roll tighter and more race-like, decrease Level 2 Roll Angle.
1. To make the tune less aggressive decrease Roll Kp.
1. To make the tune looser but with the same aggressiveness you increase Level 3 Roll Angle.
1. After you are satisfied with your roll tune, do some low speed circles to see how it feels before adjusting low speed scaling.
1. I recommend keeping the ERPM values as 3000 and 750 for now. Adjust the Maximum Scaler and do some low speed circles again to feel the effect.
1. After you have found your low speed scaling, test it under a higher load for vibration. I recommend engaging your maximum acceleration roll kp while riding uphill grass at low speed. Adjust the Pitch Filter on the pitch tune if necessary.

## Yaw Tune
1. Go to Specs and activate the Yaw Debug values. This will show appropriate information on the AppUI screen for this activity.
1. Activate yaw by twisting your body and see how the debug values react.
1. To make the yaw tighter and more race-like, decrease Level 2 Roll Angle.
1. To make the tune less aggressive decrease Roll Kp.
1. To make the tune looser but with the same aggressiveness you increase Level 3 Roll Angle.
1. To determine the minimum ERPM threshold increase and decrease it while activating yaw at low speed. If the ERPM is too low it can feel like the board is surging. If so, increase the ERPM to a sufficient rate.
1. Test the tune under higher load for vibration. I recommend engaging your maximum acceleration yaw kp while riding uphill grass at low speed. Adjust the Pitch Filter on the pitch tune if necessary.

## High Current and Surge
1. Go to Specs and activate the Surge Debug values. This will show appropriate information on the AppUI screen for this activity.
1. To set up High Current please refer [High Current](https://github.com/Izzygit/TrickandTrailReleases/wiki/High-Current). This provides the most in depth description of the parameters and their functions.
1. After High Current is set up and functioning proper you can adjust surge. Test this on grass by rapidly dipping the nose to engage surge.
1. If surge kicks too hard decrease the Max Ramp Rate. If this is decreased too much, it will eventually feel like normal board reaction and not surge.
1. If you would like more surge duration and effect increase the Max Nose Lift Angle.
1. If you find that surge is ending with a slight brake increase Setpoint Margin.
1. The return speed should be set so that it is hardly noticeable. If it is too slow you will notice that you are nose high after a surge and feel it drop you down. If it is too fast the transition out of surge feels abrupt.

## Traction Control
1. Go to Specs and activate the Traction Control Debug values. This will show appropriate information on the AppUI screen for this activity.
1. Enable traction control
1. Test the default setting on grass. Either surge the board forward and de-weight or brake hard and de-weight to get the tire to slip. Observe the debug information on APPUI.
1. Switch traction control on and off to see that it is adequately reducing wheel slip.
1. If all is working well, you can now check the Start Condition. 
    * Start Condition is modified at low speed by the Low ERPM Scaler because the board can accelerate faster at lower speeds.
    * You will see on APPUI debug, Start Acceleration, which indicates the acceleration that started wheel slip. You will also see Start ERPM Factor which is a scaling factor for low speeds. Start Acceleration must be greater than Start Condition x Start ERPM Factor in order to detect a wheel slip. You are looking to tune Start Condition, Low Erpm Scaler and Scale ERPM to do this.
    * Starting at various speeds, accelerate as fast as possible. If traction control engages when it shouldn’t, you will hear the motor click or see the results on the debug screen 
    * Adjust Start Condition, Low Erpm Scaler and Scale ERPM so that traction control does not initiate on normal acceleration.
    * If these values are tuned so that it is too hard to enter traction control you could end up with a delayed traction control reaction which can be unsafe to rude.
1. To tune the Transition, End and Hold Conditions I recommend trying the following combitions
    * Situation / Transition Condition / End Condition / Hold Condition
    * Safest / 10 / 2 / 2
    * Also safe but a bit looser landing / 5 / 2 / 2
    * Better for tricks / 5 / 6 / 2
    * For 300ms+ air time / 5 / 15 / 2
1. The ERPM Filter provides a smoother acceleration signal to use for activation and deactivation of traction control. High values can be used for a faster reaction and are considered safer. Lower values provide better performance for longer air time and tricks. Value below 15Hz are not recommended due to the delay caused by the filter.

Tip sometimes stricter front footpad settings are needed to keep the board from turning off from half switch while in traction control. I use 500ms and 200 ERPM.
