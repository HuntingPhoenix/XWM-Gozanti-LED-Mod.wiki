# Welcome to the XWM-Gozanti-LED-Mod wiki!

This project is probably similar to others you've seen.  The main difference is probably that I added a Qi wireless charge receiver to recharge the onboard Lithium polymer battery.

Here's the finished project.
![Run Rebel!](https://github.com/HuntingPhoenix/XWM-Gozanti-LED-Mod/blob/master/images/Final.jpg)

## Parts list
***
* [Gozanti cruiser](https://www.fantasyflightgames.com/en/products/x-wing/products/imperial-assault-carrier/) by Fantasy Flight
* [Qi receiver](https://www.adafruit.com/product/1901)
* [Adafruit Micri-Lipo charger](https://www.adafruit.com/product/1904)
     * [Datasheet](https://learn.adafruit.com/adafruit-microlipo-and-minilipo-battery-chargers/downloads)
* [150 mAh LiPo](https://www.adafruit.com/product/1317)
* 3x Blue LEDs ([source](https://www.adafruit.com/product/301))
* 220 ohm resistor
* 22 AWG solid core wire
* SPDT switch

## 3d printing
***
I printed everything on a Monoprice Mini Delta using transparent PLA.

You'll find four STL files in the repository.  Two are diffusers for the LEDs, and you'll need two copies of the large one.

The Qi retainer is to keep the loop from sliding around, and the last file holds the charger (on pegs) and lets you slide the LiPo in beside it.  I used supports on this print only.

## Circuits
***
![](https://github.com/HuntingPhoenix/XWM-Gozanti-LED-Mod/blob/master/images/circuit.png)
Note that I have no idea the induction on the loop, I just picked up the coil + IC from Adafruit.

**Note that this seems to be a simple Qi charging circuit!**  I can't charge this with a "nice" charger.  My Samsung branded charger + transmitter won't do it.  A cheap Qi transmitter and a simple USB power supply work.

## Assembly notes
***
This is a pretty tight fight.  I probably could have done a better job routing the wires.

**The switch position I chose isn't great.  I suggest you pick a different one.**  There's a part on the upper half of the "secondary hull" that protrudes down to allow the "primary hull" to sit down and align.  This is putting pressure on my switch and will probably someday cause issues.