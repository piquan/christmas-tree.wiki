The circuit will perform a few simple tests on power-on. If a POST test fails, it will blink the top LED red three times, and display a failure code on the remaining LEDs. The LEDs D4-D11 display the major failure code, and D12-D20 display auxiliary information; the lower-numbered LEDs are the less significant bits. The POST codes are:
* 1: Reset from unexpected cause (such as brown-out reset). Auxiliary LEDs show the contents the MCUSR register (see the ATtiny84A datasheet).
* 3: Clock divider incorrect; set clock speed to “8 MHz (internal)” and flash bootloader.
* 5: Low fuse bits incorrect
* 6: High fuse bits incorrect
* 8, 9: BRIGHT+ sensor fail; button disabled
* 12, 13: BRIGHT- sensor fail; button disabled
* 16, 17: JOY sensor fail; button disabled (not tested in dev mode)
* 20, 21: ON/OFF sensor fail; button disabled (not tested in dev mode)
* 28, 29: LOVE sensor fail; button disabled
* 36, 37: PEACE sensor fail; button disabled
