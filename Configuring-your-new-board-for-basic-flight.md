**This is a work in progress and needs help**

Once your have a dRonin compatible board, it is time to get it configured and ready for flight. Please follow the steps in this section carefully and with attention to detail. The information in this wiki is merely a guideline and may be out of date.

[[GCS User Guides]]

## Multirotors

**Please remove all propellers from the airframe before beginning this portion.**

Here is a video showing demonstrating how to get started:
[![Setup wizard demonstration](http://b.vimeocdn.com/ts/463/902/463902305_640.jpg)](https://vimeo.com/86279413)

### Update your controler with dRonin

#### Update the bootloader (optional)

CC3D : For this operation you will need to serial port (RS232C), if your computer is not provided with such a port, just buy a cheap USB to Serial adapter. From then on, Follow the [Tutorial by SouthQuay](http://www.southquay3d.com/index.php?route=news/article&news_id=9)(http://www.southquay3d.com/index.php?route=news/article&news_id=9

Instead of using the suggested _CC3D bootloader HEX_, just grab the bootloader provided in the package _bl_coptercontrol.bin_. If you're working in windows, in the installation folder of Ronin, you'll find a subdirectory called firmware_XXXXXX, with the above mentioned file.

#### Update the firmware

If you have note upgraded the bootloader, and are still with the original bootloader, you will have to upgrade the firmware from the original groundstation software. In other words, if openpilot was previously installed and the bootloader is still the openpilot one, you will have to upgrade the firmware from openpilot! This being said, the dRonin ground station manages sometimes to flash the firmware even if the bootloader is not updated.

Assuming the bootloader is updated, flashing the firmware is easy: open dRonin GCS, connect the drone and the desktop computer through usb (CC3D), go to firmware, click on **openFile**, select the firmware file (_fw_coptercontrol.tlfw_ for CC3D), click on flash. The firmware file is located together with the bootloader file. 

If you have powered the drone from the battery, chances are that it is already booted, you would then have to click on "halt" in order to release the **openFile ** button

### Setup Wizard

For setting up a multirotor there is a setup wizard that will help with many of the steps. This can be activated by selecting "Vehicle Setup Wizard" from the "Tools" menu. This wizard should walk you through the following steps:

* Configure the input type (may not perform automatically for all targets)
* Calibrate the board when level
* Select the airframe type which sets up the number of outputs
* Set the minimal pulse duration for the outputs
* Save those settings to the board

If you are using a target that says it does not support configuring the input type, please do this manually (see instructions for your particular target). After saving this, please power cycle the board.

If your vehicle type isn't listed, you'll need to use a [[Custom Frame Type]].

### Radio wizard

First apply external power to the flight controller.  Then, select "Radio Setup Wizard" from the "Tools" menu, which will guide you through detecting the sticks and calibrating your inputs.

If the flight controller hangs during radio calibration and disconnects from the groundstation, chances are that your bootloader needs to be updated. Alternatively you may try to only use 5 input channels (PWM or PPM).

Go to the FlightData tab, move the drone and check that the display updates correctly. If not proceed to attitude setup

### Attitude setup

Go to the Configuration tab.
Start the 6 point calibration that will help the control board to understand "noose down", "noose up", "bank left", etc...
Finally, Perform the automatic level detection and automatic yaw detection.
Click on save.
Go back to the Flight tab and check that display updates correctly

### First flight

Before installing propellers, please test that everything appears to be working correctly. At this point, when looking at the System Health Gadget on the main display, everything should be green.

The default arming position from the setup wizard is roll left and low throttle for one second. This should cause the status LED on the flight controller to begin blinking twice per second. As you apply throttle, the motors should all come on and respond as you expect when tilting the frame or pushing on the sticks.

**TODO: Add notes on the default flight mode configuration and the flight position stick**

Once you have verified everything seems sensible, you are ready to install propellers and have your first flight.  Good luck.

### Calibration

After your first flight, you can get serious about the calibration. This is more important if you intend to try navigation. For simpler applications, simply using the leveling procedure described in the video above is sufficient.

Autotune is the best way the get started, it will provide you with acurate PIDs **TODO**.

Once your PIDs are correct, adjust:
- Full stick rate. this determines in acro mode the rotation speed, for instance a Roll Full stick rate of 360 means that the drone will perform a full roll within in a second when full stick is applied. This setting can be found under [Configuration Tab] / [stabilization] / [Basic] screen
- Full stick angle : this determines in attitude mode the maximum angle allowed in all three axis. The default setting of 35° is for sedate flying. This setting can be found under [Configuration Tab] / [stabilization] / [advanced] screen

Here is a video showing demonstrating how to get started:
[![Calibration demonstration](http://b.vimeocdn.com/ts/465/487/465487122_640.jpg)](https://vimeo.com/87430180)

## Planes

**TODO**

* [[Plane-Tips-and-Tricks]]
* [[Level Triming|Level-Triming]]
