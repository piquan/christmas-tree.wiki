There’s a debugging port that you can connect to while developing. This uses SPI on pins that are shared with by the programmer. You can read the debugging output and send it to a USB port with an Arduino using the software at https://github.com/piquan/christmas-tree/blob/master/software/spi-slave/spi-slave.ino . You’ll need the following connections between the programming port and the debugging Arduino:
* Reset (active low): Programmer pin 5, debugging host pin 8
* Data: Programmer pin 1, debugging host pin 7
* Clock: Programmer pin 3, debugging host pin 6. Shared with a capacitive sensor, so clock invalidation is important for rejection. Christmas circuit clocks at 5kHz (100us per clpck transition); resync on delays over 10ms (50Hz).
