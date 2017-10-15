## Board Info
NORwegian Teensy Socket Edition
Comes installed with:
* TSOP48 ZIF Socket for NANDs
* TSOP56 ZIF Socket for NORs
* 2x 0.1uF decoupling capacitors for each socket (4 in total)
* 4.7k Ohm Resistor for WP (NOR Socket)
* Your choice of either pin headers or a screw terminal block for external power

Requires:
* Teensy++ 2.0
* External 3.3V DC Power Supply

## Powering the NORwegian Teensy Socket Edition
The 5V pin on the Teensy++ 2.0 is not connected to anything on the Socket Edition, so the Teensy++ 2.0 has to be powered over USB. In order to do this the 5v line needs to be cut on the bottom of the Teensy++ 2.0. Then a MCP1825 voltage regulator needs to be soldered to the Teensy++ 2.0.

### NANDs
When reading and writing to NANDs often times an external power supply isn't necessary.

### NORs
An external 3.3V DC power supply is required for reading and writing NORs.

## Using the NORwegian Teensy Socket Edition

## Troubleshooting the NORwegian Teensy Socket Edition

## Detailed Board Info

