GBE-D has three main parts:
* Sensor Logging
* Light Control
* Menu
## Sensor Logging
Sensor logging is a clone of the MVP code.  Cron calls Log_Sensors.py periodically (every 20 minutes).  This app polls the sensor(s) and writes the output to a csv file (/home/pi/data/Data.csv)
## Light Control
This is composed of four files:
* Light_Control.py
* Grow_Light.py
* Server.py
* Command_Handler.py

Light_Control is a high level class that sets up and manages the other parts.  The socket-server is a generic socket that passes off requests to Command_Handler.  Command_Handler knows about the particular request messages.  Currently the handler references the experiment in exp.py to find a module and class, then dynamically instantiates it to carry out the action.  Most of the functions are setting of the RGBW Led.

Most requests start as cron activities (lights on/off) and are dependent upon exp.py for a list of potential requests.  With a bit of modification, Socket could be switched from localhost only to process network requests, and the Command_Handler could be expanded for its own list of requests.

## Display Manager
Display_Manager provides the user interface.  It responds to the joystick and manages the screen.  This also is a service, but not a socket service.  Input comes from the joystick to drive the menu activity.

There following files are associated with the display:
* Display_Manager - sets things up and owns the control loop.  The control loop takes joystick actions and converts them to menu and display events.  Menu functions are converted into dynamically instantiated objects (display objects).
* Menu - owns the menu dictionary and sets up a memory stack to determine movements up and down the menu tree.
* Display - this is a collection of 'screens', customized for different purposes.  Display_Class is the root object from which others are sub-classed, all standard functions are found here.  A display consists of a class and a column list dictionary.  The column list dictionary defines a type of display column, the module and class to be instantiated, and configuration parameters.

Displays frequently have a confirm (Yes/No scroll) and reply (error messages and acknowledgements)

The validate function is to be over-ridden in the sub-classes to carry out requested activities.

* Column - columns are the sub-parts of a display, section of the screen (all or part) that are individually managed.  These currently are:
* Multi-line text display
* Numeric scrolls (for hour, minute, day, month, year selection)
* Short List - Yes/No selection
* Image display (full screen)