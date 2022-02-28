_Please read the [disclaimer](https://github.com/bzeiss/mister-pcbs/wiki) before consdering to use this._

This is a PCB for the Mister FPGA that extends midi functionality through the USB port. Unlike other available solutions, it is designed to be mounted below the actual Mister stack. In addition, it has some LEDs for power, midi in and midi out signaling.

### Images

<p float="left">
  <img src="https://user-images.githubusercontent.com/884834/132215326-3aca588a-d103-4381-a1b3-bc4a5d4aca4b.png" width="650">
  <img src="https://user-images.githubusercontent.com/884834/132215819-9e92a566-bedc-47fa-956c-ae22fc4e4931.jpg" width="650">
  <img src="https://user-images.githubusercontent.com/884834/132215739-6172dcc0-fc90-4df5-830a-d9d2765d3e1a.jpg" width="650">
</p>

### Schematic, Layout and Gerbers

* [Schematic](https://github.com/bzeiss/mister-pcbs/blob/main/mister-midi-pcb/pdf/schematic.pdf)
* PCB Layout (TODO)
* [Gerber](https://github.com/bzeiss/mister-pcbs/blob/main/mister-midi-pcb/gerber/mister-midi-pcb-v1.1.zip)

### Bill of Materials

| Quantity      | Label                   | Part                                      | 
| ------------- | ------                  | -------                                   | 
| 2             | R6,R7                   | 0805 10 ohm resistor                      | 
| 2             | R4,R5                   | 0805 33 ohm resistor                      | 
| 6             | FB1,FB2,FB3,FB4,FB5,FB6 | 0805 Ferrite EMI Supression Filter 1k Ohm | 
| 1             | C1                      | 0805 100nF ceramic capacitor              | 
| 2             | C2,C3                   | 0805 10uF tantalum capacitor              | 
| 1             | R1                      | 0805 2k ohm resistor                      | 
| 3             | R3,R8,R9                | 0805 220 ohm resistor                     | 
| 1             | R2                      | 0805 470 ohm resistor                     | 
| 1             | D1                      | 0805 1N4148 diode                         | 
| 1             | U1                      | SMD H11L1 opto-coupler                    | 
| 1             | U2                      | SMD 74HC14                                | 
| 1             | D2                      | 0805 LED green                            | 
| 1             | D3                      | 0805 LED blue                             | 
| 1             | D4                      | 0805 led white                            | 
| 1             | U3                      | LM1117-3.3                                | 
| 1             | J2                      | USB3 Type-A connector                     | 
| 3             | J1,J3,J4                | DIN5 Midi connector                       | 

### Build instructions

TODO

### Where can I get this?
The project is open-source and DIY. You can therefore build your own adapter and even sell them if you want. If you don't want to build one for yourself and are located in the EU, you are welcome to contact me. I may build one on demand if I have the time.