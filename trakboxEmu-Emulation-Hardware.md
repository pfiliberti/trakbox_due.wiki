# Initial Hardware Selected for Emulation
I researched many of the new processors available and wanted to try and select one that was closely supported by the Arduino Project so that others could make their own trakbox emulators rather quickly. I decided to use an older SAM3U-EK Development kit I had lying around, mainly due the the fact that it came with an included touch capable LCD Display. This Kit utilizes the SAM3U4E Processor which is very close to the SAM3X8E processor utilized in the Arduino Due. After we have proven that emulation can be accomplished with the Development Kit, I may proceed further to create an Arduino Due version as well or maybe some other Ham Developer can take that on.

***

The SAM3U-EK Kit has the following features:
* SAM3U4E QFP chip with optional socket footprint
* 12 MHz crystal and 32.768 Khz crystal for internal RTC!
* Optional SMB connector, for external system clock input
* PSRAM
* NAND-Flash
* Backup Battery
* 2.8 inch TFT color LCD display with touch-panel and backlight
* UART port with level shifter IC for standard +- 12v RS-232 output
* USART port with level shifter IC
* Audio codec with input and output jacks: stereo headphone out, stereo line in, mono microphone in
* SD/MMC interface
* 3-D accelerometer sensor
* Temperature sensor
* Reset and Wake-Up buttons: NRST, NRSTB, FWUP
* User buttons: Left and Right
* High Speed USB device port
* JTAG port
* On-board power regulation with shutdown control (by the SAM3 chip)
* Two user LEDs
* Power LED
* BNC connectors for ADC input
* User potentiometer connected to the ADC input
* ZigBee® connector
* 3x32 bit PIO connection interfaces (PIOA, PIOB, PIOC)

***
## Memory
The SAM3U4E chip embeds:
* 256 Kbytes of embedded Flash
* 48 Kbytes of embedded SRAM with dual bank
* 16 Kbytes of ROM with embedded bootloader routines (UART, USB) and IAP (In-Application Programming functions) routines.

The embedded flash has more than enough memory to store the original 64K trakbox eprom program image for emulation if required. The embedded SRAM can be used to store the 32K of emulated Trakbox RAM and still have 16K left over for general operations. The SAM3U4E features an External Bus Interface (EBI) that permits interfacing to a broad range of
external memories and virtually to any parallel peripheral. The SAM3U-EK board is equipped with two kinds of memory devices connected to the SAM3U4E EBI:
* One PSRAM (Micron MT45V512KW16PEGA 512K*16, 48-ball VFBGA), 16 bits data interface
* One NAND-Flash MT29F2G16ABD.

The PSRAM could also be used to store both the 64K Trakbox eprom program image used for emulation as well as the 32k of Emulated SRAM.  The NAND Flash can store quite a large amount of data, it may be usefule to store Satellite KEPS that could later be fed to the emulated Trakbox software. Lots of possible options. One thing in consideration is to use as many options that are also available on the Arduino Due for easier porting in the the future to that platform.

***
## ADC Inputs
There are 8 multiplexed analog channel inputs on the 12-bit ADC, and 8 multiplexed analog channel
inputs on the 10-bit ADC. One thing to note is that the original Trakbox used a 10 bit ADC. SAM3U-EK optionally connects the two ADC channels to BNC headers. One is 12-bit ADC channel 3, shared with PIO pin PB4. The other one is 10-bit ADC channel 0, shared with PIO PB5.
A potentiometer is also connected to these two channels to implement an easy access to ADC programming and debugging (or implement an analog user control such as display brightness, volume, etc.).

***
## USB
The SAM3U4E has a UDPHS port compliant with the Universal Serial Bus (USB) rev 2.0 High Speed device specification. This port could present several devices to a PC connected via USB such as a file system (To update KEPS?) or a USB Serial Port that could be used for the emulator's Serial port to talk to PC. Again lots of options.

***
## SD CARD
The SAM3U-EK has an MMC/MMCPlus high-speed 8-bit multimedia interface. This interface is used as a 4/8-bit interface, connected to an 8-bit SD/MMC card slot with card detection.
