## Component selection

### Actuators
Actuating the mechanical optic required an actively driven stroke both up and down of XXXmm. This was initially explored using custom wound solenoids, however these proved prohibitively difficult to manufacture for the required stroke length and were instead replaced with cost-effective 9g SG90 servo motors. 
The dispensing optics were actuated with the use of 9g servo motors. As shown in the mechanical design, one servo was attached to each optic and provided an actively driven stroke in both directions, opening and closing the fluid lines and air return valve. Control of these optics was handled with a NXP PCA9685 LED controller IC, providing 16 channels of individually - or bulk - controllable servo signals through I2C communication from the Raspberry Pi.

### Load cell
For mass - and by calculation, volumetric - feedback of the dispensed drink a pre-fabricated load cell was mounted to the frame, with the cup placement plate mounted on it's opposing end. Measurement of the resultant signal was managed through a dedicated load cell amplifier, an Avia Semiconductor HX711. While equivalent results may easily be achieved through the use of any analog-to-digital converter with a PGA (programmable gain amplifier), the widespread use of the HX711 and it's easily accessible libraries led to it's selection for ease of integration. 

### Proximity sensor
Detection of a cup on the plate was achieved through both the aforementioned load cell as well as the Sharp GP2Y0D805Z0F proximity sensor. As ranging of the target object was not required within the use case, a digital output fixed-range sensor allowed for the required feedback element with the only required communication a single GPIO pin.

### Solenoid drivers
As extra functionality for future development, two optional opto-isolated solenoid drivers were included within the system. Likely use-cases for these channels are the dispensing of garnish into the finished product, as well as valve-control of a cooling system.

### 4-channel ADC
Also included as future-proofing functionality was a Texas Instruments ADS1015, a multiplexing 4-channel ADC. While analog design was avoided for the produced design, leaving the functionality of digital, analag, and serial inputs for future community work was thought to be prudent 

### Debugging
For ease of hardware bring-up as well as system debugging, two GPIO pins were brought out to headers with a 0603 green LED on each. While not functionally necessary for the final design, this feature often proves invaluable when working with embedded systems, and can - like the previous two articles - be left unpopulated if so desired with no ill effects.

# Circuit design
Schematic design and PCB layout were both achieved with the use of Altium's open-hardware software CircuitMaker. In addition to the advanced layout functionality seen in modern design tools, the integration of the Octopart library and its distributor search allows the user to combine component selection and BOM generation into one task. With this utility also comes the community generated symbol and footprint libraries, and allows for faster and higher quality design than traditional tools.

Standard component selection and placement practices were adopted throughout the design. All component supply lines were decoupled locally with both 100nF and bulk capacitance, and ESD protection resistors were provided on user-facing pins. Surface mount components were used throughout, defaulting to 0402 when applicable, with all ceramic capacitors specified to 25V to prevent derating. The preferred supplier was Onecall Farnell, with criteria meeting stock selected by price, stock, and minimum order quantities.

The vast majority of the produced circuitry was placed on a shield fitted to the Raspberry Pi, with decoupling and limiting/feedback passives for the proximity sensor placed on an auxiliary board:

### Shield
![Alt text](https://github.com/uog-mai/automated-bar/blob/develop/Hardware/assets/ShieldSchematic.PNG)

### Proximity board
![](https://github.com/uog-mai/automated-bar/blob/develop/Hardware/assets/SensorSchematic.PNG)


# PCB design

The shield PCB was chosen to be manufactured externally, utilising the low-cost low-quantity prototyping service by JLCPCB. This allowed for standard 10mil trace widths along signal paths, 0.3/0.6mm vias throughout, and a solder-mask and silkscreen finish to aid hand-fabrication. The final board was a 2-layer, 1.0mm thickness, with ground planes poured on both sides. Right angled connectors allow for low-profile mounting of the Pi on the frame, with all non-test connections placed on the board's perimeter.

### Shield PCB
![Alt text](https://github.com/uog-mai/automated-bar/blob/develop/Hardware/assets/ShieldRendering.PNG)

The proximity board was produced in line with recommended layouts and previous hobby-grade designs. As such, performance was guaranteed and the design could quickly be inserted into the system. Due to the lack of complexity of the piece, it was chosen to be manufactured in-house at the University of Glasgow, with an un-finished copper exterior.

### Proximity sensor PCB
![](https://github.com/uog-mai/automated-bar/blob/develop/Hardware/assets/SensorRendering.PNG)

For full details of the electronic design and the bill of materials utilised the CircuitMaker projects are available under Creative Commons license within the community hub:

https://circuitmaker.com/Projects/Details/Peter-Fleming-2/UoG-mai-automated-bar

https://circuitmaker.com/Projects/Details/Peter-Fleming-2/GP2Y0D805Z0F
