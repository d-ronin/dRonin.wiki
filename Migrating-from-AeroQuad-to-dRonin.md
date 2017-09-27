# NOTE:  This page is a work in progress under active editing.  Nothing here is true! (yet).....


Before you can use an AeroQuad32 board with dRonin you must first flash a new bootloader onto the board.  The AQ32 v2 board uses an STM32F407 microcontroller which supports USB DFU (USB Device Firmware Updater).  This is nice because you do not need any specialized hardware in order to flash new firmware onto the microconroller.  All you need is a USB cable.  The basic steps are:
- install dfu-util for your OS/Distribution
- put the AQ32 board into Firmware Update mode
- determine the id of the board
- find the firmware for the board
- flash the firmware onto the board
- reset the board

## Install dfu-util for your OS/Distribution

The home page for dfu-util is http://dfu-util.sourceforge.net/ and the man page is http://dfu-util.sourceforge.net/dfu-util.1.html

I run Ubuntu so to install it is a 
     
     user@hostname:~$ sudo apt-get install dfu-util

(other OS and distro's please let me know what to add....)

## Place board in Firmware Update mode
In order to place the board into firmware update mode you need to power up the board with the BOOT0 pin tied to a 3.3v pin.  The BOOT0 pin is the pin that is closest to the USB jack and closest to the edge of the board.  The 3.3v pin is closest to the USB jack on the inside row of the pin header.  On the schematic, BOOT0 is JP1-1 pin 8 and 3.3v is JP1-2 pin 8.

![](http://aeroquad.com/wiki_asset.php?do=serve&pid=2174&d=1424381606)
![](http://aeroquad.com/wiki_asset.php?pid=2191&x=640)

## Test to be sure dfu-util can see the board

    user@host:~$ dfu-util -l

## Find the firmware to use
The bootloader can be found in the firmware directory.


Windwos
    
    <dRonin root>/firmware/bl_AQ32.bin

Linux
    
    <dRonin root>/firmware/bl_AQ32.bin