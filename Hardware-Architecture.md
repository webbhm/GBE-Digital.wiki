## Computing
A Raspberry Pi Zero handles the computing needs.  This is a minimal configuration that is designed to run without a monitor, keyboard or mouse.  There is no provision for wi-fi or external access (SSH, VNC).  This CPU is sufficient to run the GBE-D, but is not intended for development.  A more powerful Raspberry Pi can be substituted if other activities are desired, and additional features (wifi) can be added by simple modifications to the configuration.

### Screen

### Real Time Clock
Since it is assumed that the Raspberry Pi is not connected to the internet, there is a need for a consistent time reference.  This is supplied by a real-time clock (RTC) on the expansion board.  Battery backup keeps the clock running even when the Raspberry Pi is disconnected from power.

## Lights

### Power
### Amplifier
### LED Panel

## Fan

## Pin assignment
Assigned by Adafruit
GPIO4 - Joystick center button.
GPIO5 & GPIO6 - Connected to the two front buttons.
GPIO17, GPIO22, GPIO27, GPIO23 - The four directions on the joystick.
GPIO25 - Display control
GPIO26 - Used to turn the backlight on and off.

LED Panel
GPIO12 - Red
GPIO12 - Red
GPIO12 - Red




## Sensors
A BME280 I2C sensor is the default sensor.  It provides data on temperature, humidity and barometric pressure.

## Camera
No camera is installed at this time.

The recommended camera is a DigiCam autofocus.