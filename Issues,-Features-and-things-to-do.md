This is a list of tasks to be done.  A place to record features, bugs and other things that need work.

## To be completed:
* Wire joystick events to menu actions
* Determine if menu code should be run in foreground or made a service
* Modify sensor code to work with CircuitPython (smbus change)
* Thumb drive initialization - if present, check that has needed directory.  conditionalize on file presence check
* Set 'id' with mac address

## Issues

### Time
This is primarily an issue with timestamping the sensor readings.

Without internet, there is no time setting.  The issue is how to set the current time, and keep it accurate through power changes, etc.  The other option is to design the system to not be dependent on current time.  
* One option is to have an experiment 'Start' function and then record events as elapsed time since the start.

### Camera lighting
There may need to be a a light setting just for pictures.  The picture script will then need to:
* Record current light setting
* Set the lights to camera mode
* Take the picture
* Return the lights to their prior state