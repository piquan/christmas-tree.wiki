* JP1: Cut to disconnect J2 (0.1" programming port) pin 2 (VCC) from the board’s internal 3.3V VCC
* JP2: Cut to disconnect J3 (Tag-Connect port) pin 2 (VCC) from the board’s internal 3.3V VCC
* R8, R9: The ICSP port can interfere with capacitive sensing on the PEACE and LOVE touch sensors. Cut R8 and R9 to disconnect these from the ICSP ports.
* C7: Interference on the RST# line can cause spurious resets. These can be minimized with a small (0.47µF) capacitor as C7.
* C3, C4: Can be used for additional power filtering on the 5V line. Both must be populated. Recommend at least 6V for both.
* C6: Can be used for additional power filtering on the 3.3V line.
* R10: Normally 0Ω. Can be replaced with a small (<0.05Ω) shunt resistor for current sensing.
