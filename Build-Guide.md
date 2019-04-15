# Instructables
To view our full build guide, refer to our Instructables post [here](https://www.instructables.com/id/Automated-Bar/).

# Mechanical Build

For easiest building, use Inventor to refer to our CAD model and see the full design and fixture placement:

![](https://github.com/uog-mai/automated-bar/blob/develop/Hardware/assets/FullFrameRendering.PNG)

## You will need:

* 3D-Printer
* Dremel or bandsaw (Optional, if carbon fibre is used)
* Screwdriver
* Sandpaper

## Components
The full mechanical BOM is given below:

### Frame
* 8 x Beaumont Spirit Optic & Stand 25 ml : £18.32 - CaterSpeed/Alibaba
* 5 meters x PVC Tube (6mm x 8mm) : £5.29 - ebay
* 20 x Extrusion 90° Brackets : £7.16 - ebay
* 20 x Drop T-Nut : £3.36 - ebay
* 20 x M5 10mm : £3.39 - ebay
* Stiff Wire : £1.49 - ebay
* 4 meters x Aluminium extrusion (20mmx20mm) : £22.96 -RS
* 1 x GP2Y0D805Z0F sensor, distance, 50mm, digital : £3.14 - Farnell
* 1 x 80mm x 80mm Carbon fibre plate (any stiff material will suffice) : £2.00 - EasyComposites

### 3D printing
* 8 x Servo mount
* 8 x Plunger clip
* 1 x Proximity sensor mount
* 8 x Frame clips
* 1 x Load cell adapter
* 2 x Tube holders

## Build
1. Cut the extrusion into segments (4 x 400mm, 7 x 300mm, 1 x 150mm)

2. Assemble into a cuboid using the 90 degree brackets and T-Nuts at 90 degree junctions. Use the 400mm sections as the vertical posts, leaving one of the 300mm sections free as shown.

3. Connect the 150mm piece to the center of the lower back cross section.

4. Attach 3D printed proximity sensor and cup holder to the 150mm section as shown.

5. Epoxy the carbon fibre (or substitute) plate to the centre of the load cell adapter, clamp until set, and bolt to the end of the 15mm section using the T-Nuts and 20mm M5 bolts.

The off-the-shelf optics require a small modification to interface with the servos:

6. Remove the plastic housing and large spring from the lower section of the optic.

7. Attach the 3D printed parts and servos as shown.

8. Connect the servos to the base of the plunger, through the holes in the servo arm and the printed part, using the stiff wire.

9. Attach the optics to the stands and clamp them to the frame evenly spaced out to avoid any uneven loads.

After checking everything feels sturdy and tightened, your mechanical design is complete! 

# Electronic build

![](https://github.com/uog-mai/automated-bar/blob/develop/assets/IMG_20190403_172130.jpg)

Full PCB files and schematics can be found in the CircuitMaker project, and the final board's Gerber files [here.](https://github.com/uog-mai/automated-bar/blob/develop/Hardware/Electronics/Gerbers.zip)

## You will need
* Soldering iron with precision tip
* Tweezers
* Microscope
* Solder (thinner the better)
* Tack flux (optional, but useful)

## Build
1. Manufacture the PCB designs either yourself or through a supplier, a soldermask finish is highly recommended due to the 0402 network resistors

2. Work through each of the ICs, positioning them under the microscope, tacking a corner, and using a dragging technique with flux applied to connect each side of pins

3. Work through the passives, tacking down with flux before adding a spot of solder to each side

_Note: As the components used throughout are small, take care to not overheat the solder joints. If they begin to look clouded or peak up as you remove the iron, clean your tip, apply a dab of flux to the components, and reflow the affected joints_

4. Solder the through hole components

5. Check for continuity errors between power and ground rails or bridged pins on the ICs, and if all clear...

Finished! Place your shield on top of your Raspberry Pi, follow our software install instructions, and you're on your way to drunkenness!