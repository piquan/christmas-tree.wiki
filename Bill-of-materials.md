This BOM is what I used for the r4 (2018) release. The designators in the schematics may have changed since then.

Designators                    | Description             | Package | Manufacturer | Part Number       | Count
-------------------------------|-------------------------|---------|--------------|-------------------|------
C1, C9                         | 0.1µF capacitor, X7R    | 0805    | AVX          | 08055C104KAZ2A    | 2
C2, C5, C8, C10, C11, C12, C13 | 3.3µF capacitor, AlPoly | ⌀4.3mm  | Panasonic    | 16SVP3R3M         | 7
D1                             | RGB LED                 | 6-SMD 5mm×5mm | Wurth  | 150505M173300     | 1
D3, D7, D11, D15, D19, D23     | Red LED                 | 1206    | Lite-On      | LTST-C150KRKT     | 6
D4, D8, D12, D16, D20          | Yellow LED              | 1206    | Lite-On      | LTST-C150KSKT     | 5
D5, D9, D13, D17, D21          | Blue LED                | 1206    | Lite-On      | LTST-C150TBKT     | 5
D6, D10, D14, D18, D22         | Green LED               | 1206    | Lite-On      | LTST-C150KGKT     | 5
D24, D26                       | Schottky diode          | SOD-123 | ON Semi      | MBR0520L          | 2
D25                            | Bidirectional TVS diode | DO-214AC | Littelfuse  | SMAJ7.0CA         | 1
F1                             | 500mA polyfuse          | 1206    | Littelfuse   | 0466.500NR        | 1
J1                             | USB Micro jack          | SMT     | Molex        | 47346-0001        | 1
R1, R2, R3, R4, R5, R6         | 1MΩ resistor, ±5%, 1/8W | 0805    | open/any     | MF-RES-0805-1M    | 6
R7                             | 10kΩ resistor, ±5%, 1/8W | 0805   | open/any     | MF-RES-0805-10K   | 1
R8, R9                         | 100Ω resistor, ±5%, 1/8W | 0805   | open/any     | MF-RES-0805-100   | 2
R10                            | 0Ω resistor, <50mΩ, 2A  | 0805    | open/any     | MF-RES-0805-0     | 1
R11, R12, R13, R14, R15, R16   | 50Ω resistor, ±1%, 1/8W | 0805    | open/any     | MF-RES-0805-50    | 6
R17                            | 2.7kΩ resistor, ±5%, 1/8W | 0805    | Panasonic    | ERJ-6GEYJ272V     | 1
U1                             | ATtiny84A               | 14-SOIC | Microchip    | ATTINY84A-SSUR    | 1
U2                             | LED driver              | HTSSOP-32 | Texas Instruments | TLC5947DAP | 1
U3                             | 3.3V LDO regulator      | SOT-3   | Analog Devices | LT1129CST-3.3#PBF | 1

The specs here are for the parts I used; replacement parts may not need such tight specs.

The 150505M173300 is currently out of stock; a suitable replacement would be the Lite-On LTST-G563EGBW (but pay attention to orientation).

C5 and C8 must provide a total of at least 3.3µF with an ESR of at most 2Ω. The other electrolytics do not have particularly tight specifications.

Since the board is subject to flex during insertion / removal, I do suggest that the SMT capacitors be designed to handle that (_e.g.,_ the AVX FLEXITERM series).