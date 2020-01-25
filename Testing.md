# Testing Dashboard #

## Testing Dashboard Introduction ##
The testing dashboard allows us to easily test individual commands through shuffleboard before putting them all together. Each command registers itself with the testing dashboard, which creates a button for it on shuffleboard. If you press the button, the command executes until the command finishes or until the button is pressed again. 

## Testing Dashboard Layout ## 
The testing dashboard consists of tabs, command groups and commands. Each tab corresponds to a subsystem of the robot (e.g. drive, spinner, shooter). Each tab will contain each command related to that subsystem (e.g. defaultDrive). Common commands in the tab will be grouped together into command groups (e.g. basic, advanced). 

## Example Testing Dashboard Image ## 

![Testing Dashboard Image](https://github.com/Team1100/FRCInfiniteRecharge/blob/master/doc/images/TestingDashboardExample.png)


# Proximity Sensor Testing #
We worked on testing different proximity sensors for use in the ball intake. Below is information on the proximity sensors we tested.

## Rev Robotics 2M Proximity Sensor ##

### Sensor Information ###
https://github.com/REVrobotics/2m-Distance-Sensor

### Testing Results ###
The REV Robotics example code has not been updated to work with the 2020 wpilib. We attempted to try out the examples in a 2020 wpilib VSCode project, but the code failed to be deployed to the robot. There were errors at the portion were we tried to access the distance sensor on the I2C ports. Also, a lot of the code was underlined saying that it was using deprecated wpilib classes. We then read through the source code, but realized it wasn't making use of the I2C class, so it could not be easily ported to our current projects. We decided to test out other sensors.

## Sparkfun Sharp GP2Y0A02YK0F Distance Sensor ##

### Sensor Information ###
https://www.sparkfun.com/datasheets/Sensors/Infrared/gp2y0a02yk_e.pdf

### Testing Results ###
We decided to test the output voltage provided by the sensor when it was moved away from a yellow piece of paper. We used calipers and a vice to measure and hold things steady. Below are the results.

Format - Distance between sensor and target (cm): Output of sensor (V) 
1. 2 cm:0.81,0.81
1. 3 cm:1.60,1.63
1. 4 cm:1.68,1.62
1. 5 cm:1.55,1.57
1. 6 cm:1.70,1.69

As shown in the above results, this sensor does not work in the 0 cm to 10 cm range like claimed in the documentation. 

## MB1030 LV-MaxSonar-EZ3 Proximity Sensor ## 

### Sensor Information ###

https://www.maxbotix.com/Ultrasonic_Sensors/MB1030.htm?_vsrefdom=adwords&gclid=EAIaIQobChMI8fnPwrGf5wIVi5-zCh19OgQTEAAYASAAEgIvg_D_BwE

### Testing Results ###

This sensor reported in its datasheet that the minimum range it supported was 6 inches (e.g. anything within 6 inches of range returned the same value). The test showed this claim to be true. When the ball was within 6 inches of range of the sensor, the sensor returned an output voltage of 0.06V. When the ball was within 12 inches of range, the sensor returned an output voltage of 0.1V. Therefore, this sensor will not work for our applications since we want things on a centimeter granularity (target only a few centimeters away) and this sensor is more for longer ranges (target multiple feet away) with a granularity of a few inches.
