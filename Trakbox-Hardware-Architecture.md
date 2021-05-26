# Hardware Architecture of original Trakbox
Upon close observation of the original Trakbox Schematics and the Assembly Manual which mentions what jumpers are to be
populated on the board, we are able to deduce the hardware architecture and memory address layout of the original trakbox which will have to be emulated in software on the chosen new platform. Here is the breakdown of the hardware.

## CPU
The original trakbox hardware had the capability to use an 80c31/80c51 cpu. The CPU ran at a speed of 11.0592Mhz and this was chosen so that correct serial baud rates could easily be selected in the divide registers of the CPU. The 8051 is capable of addressing a separate device on program fetches vs external ram fetches so that the maximum size of code can be the full 65536 (0h - ffffh) address space, and the same goes for external ram memory. The 8051 is equipped with 3 8 bit i/o ports (P0 - P2), but in order to access external memory space it utilizes P0 and P2 for data bus and address bus to the external components so they are not used for i/o. P1 however is available and the signals that are used on that port are as follows:
* P1.0 - T2
* P1.1 - T2X
* P1.2 - PMW
* P1.3 - /ALD
* P1.4 - /PGMP
* P1.5 - /PGME
* P1.6 - P16
* P1.7 - LPT

## Program Memory
The original trakbox hardware had the capability of using multiple eproms with differing sizes and mapping in address space. After closely reading the assembly manual and comparing the jumper settings to the circuit in the schematic as well as the bill of materials calling for a  27c512 Eprom it was concluded that the program memory space was mapped from 0h- FFFFh or in otherwords the complete memory space available to the cpu for program memory.

## Random Access Memory
The original trakbox schematic as well as the assembly manual bill of materials indicated that a 32K static memory ic 62256 was used for storage memory. This was also powered by a backup battery when the trakbox was turned off in order to retain it's memory contents. The schematic shows that this was memory mapped starting at location 0000h and through to 7FFFh.

## I/O Mapping and Devices used
In order to interface with the real world, the trakbox utilized other integrated circuits to properly decode memory
addressing to other devices selected for their functionality. Namely, an epson real time clock ic 63421, an analog to digital converter made by NEC model UPD7004C and a common Intel 8255 PIO (Perhipheral I/O controller) providing 3
parallel input/output port (ABC) individually selectable to be input or output. Each IC is accessed by a read or write
to the external memory storage space at certain addresses decoded by logic ic's as follows:

* E000h - Real time Clock 63421
* E100h - 8255 PIO
* E200h - UPD7004C ADC
* E300h - LCD Display (Not used in Trakbox 2.0 and above).

## LCD Display
The Display utilized in the original Trakbox is an Hitachi 44780 compatible display. According to the Assembly Manual the LCD Data bus is to be connected to cn8 which is tied through a buffer IC to PORTA of the 8255 PIO. The LCD Control lines E, R/W, and RS are connected to CN3 ports 1,2,3 in order so that E was connected to signal LPT (p1.7 on 8051), R/W to P16 (p1.6 on 8051) and RS to /PGME (p1.5 on 8051).

## 8255 PIO Port Utilization
The 8255 PIO allows expansion to 3 parallel i/o ports each with a programmable direction as inputs or outputs. The 8255 in the original trakbox design was wired as follows:

* Port A - 8 Bit output bus to LCD Display.
* Port B - 8 Bit input bus to BCD Switch (Port Bits 0-3) used as mode selector. Bit 4 is tied to operate switch. Bit 5 is ADC Selector bit. Bit 7 pulled to ground to force 1200 baud.
* Port C - 8 Bit output bus to external devices.
### Port C Output Breakdown
1. Bit 0 - Azimuth Rotor Control CCW
2. Bit 1 - Azimuth Rotor Control CW
3. Bit 2 - Elevation Rotor Control Down
4. Bit 3 - Elevation Rotor Control Up
5. Bit 4 - Mic Click Down 
6. Bit 5 - AOS LED, Logic 0 lights LED tied to +5v through 470 Ohm Resistor
7. Bit 6 - Mic Click Up
8. Bit 8 - Rotor Brake

## UPD7004C ADC Input Breakdown
* ADC0 - Azmimuth Rotor Position 
* ADC1 - Elevation Rotor Position
* ADC2 - ADC2 can be tied to desciminator see Opreration Manual.
* ADC3 - Unused




