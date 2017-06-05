# Requirement
There are events which need to be sent to server while the vehicle is in motion or not, such as:
* Send IN_MOTION event when the vehicle is currently moving
* Send NO_MOTION_BEGIN event while the vehicle begin a physical stop.
...

And some actions can happen when the vehicle changes the motion state (ie: NO_MOTION -> IN_MOTION, ...) :
* Turn off tablet screen
   * Client is [Kiosk Mode](https://github.com/Tuong-Nguyen/PreparationEduLog/wiki/Kiosk-Mode) component

Therefore, we need to research solutions for motion detection
# Expectation
* Find out at least 2 options for the solution.
* Point out the pros and cons of each solution.
* Choose an option and the reason why.