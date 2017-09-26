# NOTE:  This page is a work in progress.....


Before you can use an AeroQuad32 board with dRonin you must first flash a new bootloader onto the board.  The AQ32 v2 board uses an STM32F4 microcontroller which supports USB DFU (USB Device Firmware Updater).  In order to place the board into firmware update mode you need to power up the board with the BOOT0 pin tied to a 3.3v pin.  The BOOT0 pin is the pin that is closest to the USB jack and closest to the edge of the board.  The 3.3v pin is closest to the USB jack on the inside row of the pin header.   The bootloader can be found 