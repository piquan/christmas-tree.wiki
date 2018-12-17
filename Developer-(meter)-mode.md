Developer mode is activated by holding a conductor (such as two fingers of the same hand) between 
the ON/OFF and JOY buttons during startup. This will test the LEDs at startup. It will also turn five LEDs 
on the bottom right into a capacitive touch meter for the LOVE button. Other diagnostic LEDs can be 
enabled in the source code.

The capacitive touch meter has five LEDs to show values from 1-5. The topmost illuminated LED will 
vary in brightness, so a value of 3.5 will be shown with three fully-illuminated LEDs, one half-bright 
LED, and one dark LED.

The units of indication are based on the thresholds used by the touch sensors. The system uses 
Schmitt triggering for the touch sensors. The “on” threshold is 4, and the “off” threshold is 2. 
The thresholds for the touch sensors are continuously recalibrating, so holding down the touch sensor 
for a long time will eventually cause it to read as 0. 