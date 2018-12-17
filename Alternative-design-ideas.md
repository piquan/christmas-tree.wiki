I originally designed this around a pretty simple rule: what was I willing to spend to get each feature available to my friends and family? Several of my friends are makers, so I wanted some degree of programmability. I was also willing to spend a bit more for features like decorative components than were strictly necessary.

# For any market

To manage price, nearly any mass-marketed design needs to drop some features.

* Ditch the electrolytics
* Use a cheaper voltage regulator
* Eliminate the rapid-prototyping features (like solder jumpers, DNP parts, and the current-sense resistor space) if they caused board layout concerns

# Wide product base

This design minimizes price and maximizes durability, at the expense of post-manufacturing flexibility.

* Investigate a PIC microcontroller instead of an ATtiny
* Consider a conformal coating
* Eliminate the reprogrammability features
** 0.1" ICSP headers
** Leg holes on the Tag-Connect connector
** Resistors between the microcontroller and the ICSP headers
* Populate the RST# line's protection diode and startup capacitor

# Targeted for programmers

This design maximizes reprogrammability, at the expense of cost.

* Make it programmable from the Arduino IDE using conventional tools
** Switch to an ATmega328p
** Use an FT232 or ATtiny8 as a USB-Serial converter
* Switch to a DIP-socketed microcontroller (there are SMT DIP sockets to keep manufacturing costs down)
* Route as many unused I/O pins as possible to easily-accessible connectors. (I used all the I/O pins on the ATtiny84A, but the ATmega328p has more pins.)

# Targeted for makers

This design works as a decorative portion of a larger system. A separate microcontroller is required.

This has a particular draw: as a subassembly, it might be exempt from FCC part 15 requirements. I haven't talked to a lawyer about this, though; talk to a lawyer before taking this road.

This could be designed as an Arduino shield or Raspberry Pi HAT. I haven't thought about the mechanical requirements of keeping the board upright, though.

* Eliminate the microcontroller
* Use I²C or SPI controlled capacitive touch and LED controllers
* Route the I²C or SPI buses to accessible parts of the board, probably near the bottom