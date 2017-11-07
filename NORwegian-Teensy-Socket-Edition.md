![With Teensy++ 2.0 installed](https://i.imgur.com/OxOtkvV.jpg)

# Everything has now been moved to a GitHub Page https://zeigren.github.io/

Currently for sale on the AssemblerGames Marketplace
https://www.assemblergames.com/threads/norwegian-teensy-nand-nor-reader-writer-ps3-downgrading.67027/

# Board Info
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

![](https://i.imgur.com/KIAuCVC.jpg)

# Using the NORwegian Teensy Socket Edition
Since these are sockets and not clips the NAND or NOR has to be desoldered and put into the socket. If you're not super confident in soldering very small things (each pin is only 0.20mm/0.008in thick) this is not the edition for you.

On the Teensy++ 2.0 these pins are not connected to anything on the Socket Edition: B7, ALE, R, GND(pin next to R), +5V, and the three pins for the reset button. 

So you don't need to connect those to the Socket Edition. However I left the holes for all of those on the Socket Edition (except for the three for the reset button), so if you already have pin headers on your Teensy++ 2.0 you don't have to remove them.

On the Teensy++ 2.0 the holes for E4 and E5 are smaller than standard pin header size, so a bit of wire or a smaller pin will need to be used to make a connection to the Socket Edition. I usually use cut off leads from caps or resistors.

In order to insert the NAND or NOR you have to push down on the top of the socket to retract the top pins. Then place the NAND or NOR in with the dot lined up with the 1 on the circuit board.

![Like this](https://i.imgur.com/E8PbUZi.jpg)
Like this

For NOR use NORway, for NAND use NANDway SBE (Signal Booster Edition).

See the PS3 Downgrading wiki page for more info on NANDway and NORway.

# Powering the NORwegian Teensy Socket Edition
The 5V pin on the Teensy++ 2.0 is not connected to anything on the Socket Edition, so the Teensy++ 2.0 has to be powered over USB. In order to do this the 5v line needs to be cut on the bottom of the Teensy++ 2.0. Then a MCP1825 voltage regulator needs to be soldered to the Teensy++ 2.0.

## NANDs
When reading and writing to NANDs often times an external 3.3V DC power supply isn't necessary.

## NORs
An external 3.3V DC power supply is required for reading and writing NORs.

# Troubleshooting the NORwegian Teensy Socket Edition

## Unknown Chip
If you get an unknown chip error this is usually because the socket isn't making good contact with the pins.

* Check to make sure all the pins on the NAND or NOR are straight and evenly spaced
* Check if the pins on the NAND or NOR sit completely flat, sometimes one will be higher or lower then the others
* Use a jewelers loupe/magnifying glass/microscope to line up the pins on the NAND or NOR with the pins in the socket
* Check Read Error section

## Read Errors / Dumps don't match
If the chip is recognized but your dumps don't match up or have lots of errors I've found power problems to usually be the cause.

* Make sure the 5v line on the Teensy is cut and that the 3.3V regulator on it is working (test for 3.3V at the 5V pin)
* If dumping a NAND try using external power
* You might have a "noisy" power supply, try adding a 10uF and a 100uF capacitor in parallel with your external power supply in order to try and mitigate the "noise".

# Detailed Board Info

NOR uses this pinout

![](https://i.imgur.com/Zx64QzN.gif)

Exception being that there is a 0.1uF capacitor connected to pins 29+33 and 43+52.

NAND uses this pinout for NANDway SBE (Signal Booster Edition). 

![](https://i.imgur.com/hodHGCp.jpg)

However there is no actual "signal boosting" on this board , there is only one connection each for WE, ALE, CLE, and RE. The signals don't really need to be boosted when there is such a short direct connection between the Teensy++ 2.0 and the NAND. 0.1uF capacitors connected to pins 12+13 and 36+37.

# Photos
![Bare Board Top](https://i.imgur.com/JpjX1oX.jpg)
Bare Board Top

![Top With Sockets and Teensy++ 2.0](https://i.imgur.com/Y73uqSJ.jpg)
Top With Sockets and Teensy++ 2.0

![Bottom with Sockets Installed](https://i.imgur.com/MdSOWkf.jpg)
Bottom with Sockets Installed