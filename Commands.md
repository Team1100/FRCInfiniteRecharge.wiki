This wikipage contains a list of all of the commands implemented for the robot. The commands are grouped by subsystem. It is recommended to go through the wikipage on each subsystem before looking at the commands.

## Drive Commands ##
1. DefaultDrive - This passes joystick input to a TankDrive drive train. 
1. TimedForward - This commands drives the robot for a certain amount of time (value can be taken in for the testing dashboard if you don't want to use the default value). This command will be used in autonomous mode. 

## Spinner Commands ##
1. DeploySpinner - This fires a piston containing the spinner subsystem up. This needs to be done before the other spinner commands are run.
1. RetractSpinner - This retracts the piston (pulls the spinner subsystem back down into the robot). 
1. SpinSpinner3Times - This spins the spinner between 3 and 4 times (starts counting at blue). Note that the command stops if the color wheel remains at the same color more than a set amount of time.
1. SpinSpinnerMotorTimed - This spins the spinner motor for a certain amount of time. 
1. SpinSpinnerToColor - This spins the spinner to a specific color specified in the SmartDashboard. Note that the command stops if the color wheel remains at the same color more than a set amount of time.

## Ball Intake Commands ##
1. SpinIntakeRoller - 
1. SpinConveyor1Timed - 
1. DefaultIntake - 

## Shooter Commands ##
1. 

## Turret Commands ##
1. DefaultTurret - This takes in input from the Xbox controller and rotates the turret based on the input.

## Climber Commands ##
1. 
