Eventually, I plan to write a library to allow easy use of the i2C USB HUB, but for now you can reference the "Arduino_Example_Sketch.ino" to show how to use the device without a library. Here is some information on this code. The code has 4 functions;

startup(address): Initializes the i2C USB Hub, and sets the address

setPort(port, mode): Define a port (1 through 4, numbered from left to right when the USB ports face you), and a mode (0 for off, 1 for on). This enables or disables power to the port, but does not impact the ground or data pins. If the LEDs are enabled, they'd turn on when the port is enabled. 

setLEDs(mode): Enables (1) or disables (0) the status LEDs. These LEDs will reflect if a port is on or off. 

setCurrent(mode): Sets the current limit of the ports to either high (1) or low (0). 