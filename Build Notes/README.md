## Functional parts build notes (to get the Printer up and running)

These notes are for the **Voron Trident R2 Ultra** kit. Compared to the stock Trident, this kit uses:
- a Cartographer probe instead of an inductive probe (it is your Z endstop and does the bed mesh),
- a CAN toolhead (BTT EBB SB2209 with the SB0000 board) and an umbilical with a metal movable hinge instead of the X/Y cable chains,
- a Manta M8P V2.0 with CB1 instead of a Spider and a Raspberry Pi,
- RGB LED strips, a USB wide-angle camera and a Nevermore air filter,
- a 5" HDMI touchscreen instead of the mini 12864 LCD.

Start with the [Stock Voron Trident Manual](https://github.com/VoronDesign/Voron-Trident/tree/main/Manual). All page numbers below refer to the Trident manual, version 2026-06-24 (the date is on the cover page). If your manual shows a different date, the page numbers may not match.

Be aware that the Trident Manual uses a 250mm Version of the Trident, so some dimensions may seem wrong if you build a 300mm/350mm Version.

Keep the [Trident R2 Ultra wiring diagram](https://drive.google.com/file/d/1w0YmK1xQabI2Orq0_y4zPkoxEhtofWub/view?usp=sharing) and the [Trident R2 Ultra instruction](https://drive.google.com/file/d/1T1pCWad97N0SlEQknry2k6rlXmg9pacp/view?usp=sharing) at hand, you will need them along the way.



### P. 60-63 Trident manual:

Build the endstop pod for individual endstop switches (p. 60-61), your Y endstop sits under the A Motor mount. Skip the XY endstop PCB bumper (p. 62) and use the M5x16 BHCS on p. 63, not the sensorless homing variant.



### P. 72-75 Trident manual:

The manual only uses every second hole of the rails. If your rails have an even number of holes (this depends on the size you build), work from the outside inward and use both center holes, as described on p. 71.

Small reminder: The carriages are designed to slide along the rail easily. This unfortunately also includes sliding off the rails. Dropping the carriage likely damages it irreparably. ALWAYS put the little black rubber Carriage stoppers back on the rail (into the holes without screws) until your printer is up and running!



### P. 121 & 139 Trident manual:

Skip the XY cable bridge, you use an umbilical and no cable chain on X and Y. On p. 139, use M5x10 BHCS to attach the XY joint instead, like the manual says for umbilical setups.



### P. 126 Trident manual:

Use the plain accent part. Your X endstop sits on the toolhead and your Y endstop under the A Motor mount, so you don't need the XY endstop PCB version.



### P. 135 Trident manual:

Again, the rail is only screwed down every second hole. With an even number of holes, work from the outside inward and use both center holes (p. 71).

Small reminder (again): The carriages are designed to slide along the rail easily. This unfortunately also includes sliding off the rails. Dropping the carriage likely damages it irreparably. ALWAYS put the little black rubber Carriage stoppers back on the rail (into the holes without screws) until your printer is up and running!



### P. 146-147 & 155-157 Trident manual:

These pages build the stock X carriage. This kit uses the Cartographer instead of the inductive probe. Build the X carriage with the Cartographer mount as shown in the [Cartographer docs](https://docs.cartographer3d.com/cartographer-probe/installation-and-setup/probe-installation/stealthburner-cw2-mount/), and clamp the AB belts into it at the points where the manual clamps them into the stock carriage (p. 147 and p. 155-157). Make sure your AB belts are exactly the same length and have the exact same amount of teeth!



### P. 162-163 Trident manual:

Skip these steps, you don't use the inductive probe. The Cartographer replaces it.



### P. 170-171 & 185 Trident manual:

Skip these steps, you don't use this Z endstop. The Cartographer is your Z endstop.



### P. 188-189 Trident manual:

Switch to the [Stealthburner manual](https://github.com/VoronDesign/Voron-Stealthburner/tree/main/Manual). You will mount the finished toolhead on the X carriage later.



### P. 13 Stealthburner manual:

You use a Toolhead PCB, so install these two heat inserts.



### P. 14 Stealthburner manual:

Skip



### P. 30 Stealthburner manual:

Follow [this Video Guide](https://www.youtube.com/watch?v=ly22qmB3NxE&t=1s) on how to set the gear mesh on your CW2.

Follow [this video Guide](https://www.youtube.com/watch?v=L1gxBCiE0pk) on how to set the Anti-Squish as well.



### P. 31 Stealthburner manual:

Skip for now, we will install our Version of the Anchor later.



### P. 34 Stealthburner manual:

You don't need to fix the Cable Cover down with the M3x6 BHCS now, you will need to access this later.



### P. 36-43 Stealthburner manual:

All Hotends are mounted in a similar pattern and pretty self-explaining, your hotend mount and hotend will look different. With the TZ V6 2.0 hotend you use the V6 printhead parts.



### P. 46-51 Stealthburner manual:

Be very careful with the cables, you can easily rip them off the LED PCB, which leads to this LED and the following ones not working.



### P. 53 Stealthburner manual:

Be sure that your fan blows in the right Direction. Look at the arrows on the fan. Additionally, the Sticker on the fan is on the back pointing towards the Hotend. You want the fan to blow air into the hotend, not trying to pull the air out. This destroys your fan and your whole hotend mount because of heatcreep.



### P. 56 Stealthburner manual:

You don't need to screw the 5015 fan into the SB Face, you will install the SB0000 Fan PCB there later.



### P. 58 Stealthburner manual:

All parts of the Stealthburner are now pretty much finished. Now you will need to install the Can-Board on there and do some basic wiring. Switch to the [SB2209 RP2040 Manual](https://github.com/bigtreetech/EBB/tree/master/EBB%20SB2209%20CAN%20%28RP2040%29/Build%20Guide).



### P. 02 SB2209 manual:

Now you need to screw down the 5015 fan with the SB0000 PCB :)



### P. 03/04 SB2209 manual:

You need to select Vin (24V) for all fans. Be sure to wire Gnd to Gnd and 24V to 24V! Otherwise you will experience magic smoke later.



### P. 05 SB2209 manual:

Skip



### P. 06 SB2209 manual:

Be sure to wire Gnd to Gnd, Signal to Signal and 24V to 24V! Otherwise you will experience magic smoke later.



### P. 13 SB2209 manual:

You Need to set the switch to 1: on; 2: on; 3: off; 4: on



### P. 15 SB2209 manual:

Skip



### P. 16 SB2209 manual:

Be sure to use the endstop labeled "To CAN\_Endstop" which is the one with the short wires. This is your X endstop.



### P. 18 SB2209 manual:

Skip



### P. 19 SB2209 manual:

Skip, Stealthburner will be assembled later.



### P. 24 SB2209 manual:

You will need to strip down the insulation a bit so you have enough cable length to connect the cable to the PSU and to the Can port. Flashing the toolhead will be done later.

Use the tight cable sleeve around the cable.

Now mount the finished toolhead on the X carriage.



### Cartographer:

Connect the Cartographer cable to the SB0000 board as shown in the [Trident R2 Ultra wiring diagram](https://drive.google.com/file/d/1w0YmK1xQabI2Orq0_y4zPkoxEhtofWub/view?usp=sharing). The CAN version of the Cartographer runs on **5V**. Connecting it to 24V destroys it beyond repair, so check the pins twice!

Make sure the bottom of the Cartographer sits 2.6-3mm above the tip of the nozzle and that there is no metal directly above the coil (see the [Cartographer hardware setup](https://docs.cartographer3d.com/cartographer-probe/installation-and-setup/probe-installation/)).

Use the silicone nozzle scrubber that comes with the Cartographer and mount it on the gantry with the [Nozzle Clean Mod](https://www.printables.com/model/882364-new-version-adjustable-gantry-mounted-nozzle-seal). In touch mode the Cartographer touches the bed with the nozzle, so the nozzle has to be clean.

Toolhead and Cartographer are now completed and installed. Switch back to p. 190 of the original Trident manual.



### P. 205-209 Trident manual:

Rotate the DIN rails 90° compared to the original layout. The wiring diagram says so too: the DIN rails have to be parallel to the bed extrusions, otherwise the wires may not be long enough.



### P. 214-216 Trident manual:

Skip; Raspberry Pi mounting and 5v PSU mounting is not needed. Instead, mount the CB1 / CM4 on the Manta.



### P. 224 Trident manual:

You use the 3in6 Power Distributor instead.



### P. 228 Trident manual:

Another small reminder, you don't use a 5v PSU.



### P. 229 Trident manual:

Small reminder, you don't use a Raspberry Pi.



### P. 231 Trident manual:

Skip; the Cartographer is your Z-Endstop, your X Endstop is connected to the SB2209 (see p. 16 of the SB2209 manual) and your Y endstop sits under the A Motor mount (p. 60-61).



### P. 234-236 Trident manual:

Skip these steps, instead configure your Manta like this:

[M8P\_v2 Jumper / Driver marking](https://github.com/FORMBOT/Voron-Trident/blob/main/Diagrams/M8P_config.pdf)

Place a Jumper on all yellow marked pins and place the TMC2209s with attached heatsink on all driver ports with a blue circle after installing the jumpers.



### P. 238 Trident manual:

Check the 115V / 230V switch on the 24V PSU and set it to your mains voltage (there is a photo of it in the wiring diagram).



### P. 240-242 & 247 Trident manual:

The mains wiring goes through the 3in6 Power Distributor instead of the Wagos, use the [Trident R2 Ultra wiring diagram](https://drive.google.com/file/d/1w0YmK1xQabI2Orq0_y4zPkoxEhtofWub/view?usp=sharing). Leave the cables to the 5v PSU out.



### P. 243 Trident manual:

The Z-Endstop cables are not needed.



### P. 244-245 Trident manual:

The Nevermore sits under the print bed and its cable runs through the Z chain as well. If you want to install it now, see the Nevermore section below.



### P. 246 Trident manual:

Be **100%** sure that the SSR cables are connected correctly, **otherwise your printer is _not_ safe to be powered on**.



### P. 248 Trident manual:

Skip, you don't use a standard Raspberry Pi.



### P. 249-252 Trident manual:

These steps are for a Fysetc Spider and a Raspberry Pi. Use the [Trident R2 Ultra wiring diagram](https://drive.google.com/file/d/1w0YmK1xQabI2Orq0_y4zPkoxEhtofWub/view?usp=sharing) instead.

For now, connect the SSR, 24V from the 24V PSU and the bed thermistor. The Z-Endstop cable is not needed.

Connect the B motor (left motor) to X Motor.



### P. 253-263 Trident manual:

Skip these steps, you use an Umbilical with a metal movable hinge on X and Y. The photos are on p. 7-13 of the [Trident R2 Ultra instruction](https://drive.google.com/file/d/1T1pCWad97N0SlEQknry2k6rlXmg9pacp/view?usp=sharing):

Slide the red bracket and the PG7 joint onto the CAN cable and leave 14cm of cable between the connector and the bracket. Put the corrugated tube over the cable, bind the swing arm to it (leave 13cm as shown in the instruction) and fix the swing arm and the cable together with zip ties.

Fix the red bracket onto the extruder with M3x20 and M3x8 SHCS ([Umbilical Mount for CAN](https://www.printables.com/model/464735-pg7-cnlinko-lp-12-mount-for-sb2209-sb2240)) and plug the cable into the CAN board.

Mount the movable hinge on the top extrusion with M5x10 FHCS and an M5 T-nut, then fix the swing arm onto the hinge.

Pass the cable through the hole in the back right corner into the electronics compartment, together with the A Motor cable and the Y Endstop cable. Mount the cable clips onto the extrusion, wrap the cables in the sheath and bind them to the extrusion with zip ties. Fix the decorating part at the bottom with M3x8 SHCS and an M3 T-nut.

Connect the CAN-Cable to the CAN-Port on the M8P (marked in the wiring diagram) and the two power wires to the 24V PSU: red to "+", black to "-". If you think the cables are not long enough, you haven't done [this step](https://github.com/FORMBOT/Voron-Trident/tree/main/Build%20Notes#p-24-sb2209-manual).



### P. 264 Trident manual:

The X endstop is already connected to the SB2209, connect the Y endstop as shown in the wiring diagram.



### P. 265 & 267 Trident manual:

Skip these steps. The extruder motor, the hotend, the fans and the probe are all connected to the toolhead board, not to the M8P.



### P. 266 Trident manual:

Connect the A motor (right motor) to Y Motor. The fans on this page are connected to the toolhead board.



### P. 268 Trident manual:

Connect the three Z motors to Z0, Z1 and Z2 as shown in the wiring diagram.



## Cosmetic parts build notes (not needed to get the printer running)



### P. 271 & 273-275 & 278 Trident manual:

Skip the LCD steps (on p. 278 only the LCD part) and mount the touchscreen instead, with the [BTT HDMI5 V1.2 display mount](https://www.printables.com/model/926845-btt-hdmi5-v12-display-mount-voron). Connect it to the M8P with the HDMI cable and the USB cable, as shown in the wiring diagram.



### P. 286 & 288 Trident manual:

Use the [Trident R2 Ultra wiring diagram](https://drive.google.com/file/d/1w0YmK1xQabI2Orq0_y4zPkoxEhtofWub/view?usp=sharing) to wire the two electronics fans. The Nevermore goes to the fan port next to them (see below). The LCD cables on p. 288 are not needed.



### P. 289-290 Trident manual:

Don't close the electronics compartment yet, you will need to access this while flashing the boards (and for the RGB LED strips, the camera and the Nevermore, see below).



### RGB LED strips:

The strips go on the left and right top extrusions. The photos are on p. 5-7 of the [Trident R2 Ultra instruction](https://drive.google.com/file/d/1T1pCWad97N0SlEQknry2k6rlXmg9pacp/view?usp=sharing).

Pass the RGB cable up through the back right corner. Route one end along the back to the left top extrusion and the other end to the right top extrusion.

Mount the LED strips onto the top extrusions with the bakelite isolation columns, M3 T-nuts and M3x12 SHCS.

Connect the cable to the "RGB Strips" port on the M8P as shown in the [Trident R2 Ultra wiring diagram](https://drive.google.com/file/d/1w0YmK1xQabI2Orq0_y4zPkoxEhtofWub/view?usp=sharing). Be sure to wire Gnd to Gnd and Signal to Signal! Otherwise you will experience magic smoke later.

Do this before you install the panels (p. 291 onwards), routing the cable is much easier now.



### USB camera:

The camera sits on the front top extrusion. The photos are on p. 1-5 of the [Trident R2 Ultra instruction](https://drive.google.com/file/d/1T1pCWad97N0SlEQknry2k6rlXmg9pacp/view?usp=sharing).

Put two M5 ball nuts into the front top extrusion.

Pass the USB cable from the bottom through the small hole in the front corner, put it into the slot of the vertical extrusion and cover it with the sealing strip.

Fix the black plastic part onto the front top extrusion with M5x10 BHCS and connect the USB cable to the webcam.

Fix the webcam onto the red plastic part with M2x10 self-tapping screws, then push the red part into the black part by hand. Cover the rest of the cable with sealing strip.

Plug the other end into a USB port on the M8P (see wiring diagram). You will set up the camera in the web interface later, after flashing.



### Nevermore air filter:

The Nevermore sits under the print bed. The photos are on p. 14-19 of the [Trident R2 Ultra instruction](https://drive.google.com/file/d/1T1pCWad97N0SlEQknry2k6rlXmg9pacp/view?usp=sharing).

Press the M3 brass nuts into the printed parts with your soldering iron, like heat set inserts. Put the activated carbon bag into the red printed part and screw the cover on.

Insert the magnets, put the cables into the groove and insert the blower fans. Put the Wago connectors into the socket and install the bracket with M3x12 BHCS.

Connect the fan cables to the Wagos: red wires to "+", black wires to "-".

Insert M5 T-nuts into the left extrusion under the print bed and fix the box with M5x10 BHCS. Then put the two boxes together, the magnets hold them.

Pass the cable through the Z chain into the electronics compartment and plug it into the Nevermore fan port on the M8P as shown in the wiring diagram.



#### Don't power on the printer if you are not 100% sure you wired everything correctly! And have a look into the [Trident R2 Ultra instruction](https://drive.google.com/file/d/1T1pCWad97N0SlEQknry2k6rlXmg9pacp/view?usp=sharing).
