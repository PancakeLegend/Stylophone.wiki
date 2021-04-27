So you've got a bag full of parts in front of you and want to turn it into something fun? It looks like you're in the right place! Let's guide you through the assembly process. Please read the entire guide before starting.

### Assembly time: 30-45 minutes

![Stylophone](https://github.com/PancakeLegend/Stylophone/blob/main/Wiki%20Resources/Stylophone.jpg)

## Assumed knowledge

If you haven't soldered before, don't worry. While it would be helpful if you have some experience, there's no reason why this can't be a great first soldering project. 

There's nothing tricky here, so any basic through-hole soldering tutorial will have you covered. [Here's a good one.](https://www.youtube.com/watch?v=DJH7VLGJ4fs)

## Safety

Wear protective glasses when soldering and cutting the legs of components. The legs can fly off unexpectedly when you snip them!

Button batteries can be very harmful if swallowed. Keep this device (and its battery) safe from small children and animals.

## In the kit

Stylophone v1-1 circuit board (PCB)

2 Capacitors, 13 Resistors

CR2032 Battery holder (CR2032 Battery not included)

7555 Timer, Speaker, Switch

90° Header pin, Jumper wire

![Kit Contents](https://github.com/PancakeLegend/Stylophone/blob/main/Wiki%20Resources/Kit-Contents.jpg)

## Required tools

Soldering iron
- Solder
- Wet sponge / brass wool
- Safety glasses
- Exhaust fan

A workbench or something to protect your table (a wooden chopping block is fine).

Multimeter

Side cutters

![Tools](https://github.com/PancakeLegend/Stylophone/blob/main/Wiki%20Resources/Tools.jpg)

# Let's get started!

The order of assembly is designed so for ease of soldering. The components closest to the board are easiest to assemble when the board can sit flat on the table when upside down. With that in mind, let's start with the resistors.

## Resistors

We'll begin with the resistors. Before we can insert them, first we need to identify the value of the resistors so we know where to put them. To do this, we'll use a multimeter.

Set your multimeter to the resistance mode. Resistance is measured in Ohms and is represented using the Ω symbol (Greek Omega). Rotate the selector of the multimeter to the Ω symbol and you're set.

![Multimeter](https://github.com/PancakeLegend/Stylophone/blob/main/Wiki%20Resources/Multimeter.jpg)

Place the two ends of your probes on the leads of a resistor to check its value. Resistors don't have polarity (+ and -), so the direction they go doesn't matter. This remains true when you insert the resistors into the board.

![470Ω Resistor](https://github.com/PancakeLegend/Stylophone/blob/main/Wiki%20Resources/Resistor-470%CE%A9.jpg)

Now you know the value of the resistor, check where it goes using the [table below](https://github.com/PancakeLegend/Stylophone/wiki/Assembly-Guide#resistor-values). Bend the legs of the resistor and insert it into the right location.

Note that the values may not be exactly the values in the chart, they'll probably be off by about 1% - this is normal. These slight differences aren't enough to impact how well it works.

### Resistor values	

|    |    |    |
| -- | -- | -- | 
|R1| 	B| 	**2.5kΩ**|
|R2|	A#|	**470Ω**|
|R3|	A|	**470Ω**|
|R4|	G#|	**470Ω**|
|R5|	G|	**510Ω**|
|R6|	F#|	**510Ω**|
|R7|	F|	**560Ω**|
|R8|	E|	**620Ω**|
|R9|	D#|	**680Ω**|
|R10|	D|	**750Ω**|
|R11|	C#|	**750Ω**|
|R12|	C|	**750Ω**|
|R13|	|	**10kΩ**|

![Insert Resistor](https://github.com/PancakeLegend/Stylophone/blob/main/Wiki%20Resources/Resistor-Insert.jpg)

After inserting each resistor, flip the board over and bend the legs out slightly to keep it in place.

You can insert all the resistors first, then solder them all at once. Alternatively, you can solder in one resistor at a time while you go. In either case, it will be easiest if you cut off the legs with the side cutter after you solder each resistor so they don't get in the way.

![Resistor Soldered](https://github.com/PancakeLegend/Stylophone/blob/main/Wiki%20Resources/Resistor-Solder.jpg)

Note that the resistors R1-R12 are ordered from **Right to Left** on the circuit board. While the stylophone might still work if you get some of the resistors in the wrong order, you won't be able to play any tunes you know because the notes will be wrong. Stay focused, you'll be fine.

## Stylus Header

This one can be a bit tricky to keep straight. To make things easier, insert the header pin into the jumper wire so it sits level with the PCB when you solder it. You can use some tape to hold the wire in position for soldering.

![Insert Header into Jumper Wire](https://github.com/PancakeLegend/Stylophone/blob/main/Wiki%20Resources/Stylus-Header-01.jpg)

![Stylus Header](https://github.com/PancakeLegend/Stylophone/blob/main/Wiki%20Resources/Stylus-Header-02.jpg)

Remove the jumper wire after the header is soldered in place so it doesn't get in the way.

## 7555 Timer

Note: The pins of the IC can get a little bent in transit, inspect and carefully straighten them if necessary.

When inserting the IC into the PCB, make sure that the notch on the IC is oriented correctly with the notch in the footprint on the circuit board.

![7555 Timer Notch](https://github.com/PancakeLegend/Stylophone/blob/main/Wiki%20Resources/7555-Notch-Annotate.jpg)

With the IC inserted and oriented correctly, flip the PCB over and solder all 8 pins.

Pro Tip: For a component like this, it's good practice to solder one pin, then make sure the component is properly seated by pushing on the component while re-melting the solder. You can then solder the rest of the pins.

## Battery Holder

Before installing the holder, put some solder on the battery contact pad. You don't need much - the thinner the better.

![Battery Contact](https://github.com/PancakeLegend/Stylophone/blob/main/Wiki%20Resources/Battery-Contact.jpg)

Align the battery holder using the footprint on the PCB as a reference, then flip the PCB over and solder from the back. If it's not fully inserted, re-melt the solder briefly while pressing on it. Because there's a lot of metal in the holder, it may take a little longer for it to heat the pad and pin so it will solder well. It may take 3-5 seconds instead of the typical 1-2 seconds before it takes the solder.

![Battery Holder](https://github.com/PancakeLegend/Stylophone/blob/main/Wiki%20Resources/Battery-Holder.jpg)

## Capacitors

C1 is a ceramic capacitor that looks like a brown blob. This capacitor doesn't have a polarity. Insert it and bend the legs out slightly to hold it in place when soldering.

![C1 Capacitor](https://github.com/PancakeLegend/Stylophone/blob/main/Wiki%20Resources/Capacitor-C1.jpg)

C2 is an aluminium electrolytic capacitor. This capacitor does have a polarity. **It is important that this component is inserted the right way around.** One of its legs will be longer than the other one, this is the anode (+). Make sure that you insert the capacitor in the correct orientation.

![Electrolytic Capacitor](https://github.com/PancakeLegend/Stylophone/blob/main/Wiki%20Resources/Capacitor-Annotate.jpg)

|    |    | 
| -- | -- | 
| C1 | **100 nF**     | 
| C2 | **10v 100uF**  | 

Solder the capacitors in place then cut the legs with the side cutters.

## Speaker

Make sure the + on the plastic case and on [the bottom](https://raw.githubusercontent.com/PancakeLegend/Stylophone/main/Wiki%20Resources/Speaker.jpg) of the speaker aligns with the + on the board. You got this.

![Speaker](https://github.com/PancakeLegend/Stylophone/blob/main/Wiki%20Resources/Speaker-Case.jpg)

## Switch

It doesn't matter which way round the switch goes. Solder one pin, make sure it's straight, then solder the other two.

![Switch](https://github.com/PancakeLegend/Stylophone/blob/main/Wiki%20Resources/Switch.jpg)

## Nearly there

Insert a CR2032 battery (not included) under the battery holder. The flat side should be up. This usually fits quite tightly.

Put the jumper wire back onto the header pin.

Turn it on.

Tap the keyboard pads with the end of the jumper wire.

Have fun!
 
