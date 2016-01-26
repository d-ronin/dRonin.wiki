This is a work in progress and needs help!

**Vocabulary**
* FlightController : the electronic device mounted in the aircraft. Such device can be a CC3D, Naze32, etc.. Sometime the flight-controller is called "target".
* GCS (a.k.a Ground Station) : the software loaded on your computer, laptop or even android device and used to setup the flight-controller.
* Aircraft  : the vehicle (quadcopter, plane, etc.) the flight-controller is installed in.
* more [[Vocabulary & Concepts]]...

Once your have a dRonin compatible FlightController, it is time to get it configured and ready for flight. Please follow the steps in this section carefully and with attention to detail. The information in this wiki is merely a guideline and may be out of date.

**Please remove all propellers from the airframe before beginning this portion.**

Here is a video showing demonstrating how to get started (unlike the author, remove the propeller!):
[![Setup wizard demonstration](http://b.vimeocdn.com/ts/463/902/463902305_640.jpg)](https://vimeo.com/86279413)

# Update your controller with dRonin

## Update the bootloader (optional)

CC3D : For this operation you will need a serial port (a.k.a RS232C), if your computer is not provided with such a port, just buy a cheap _USB to Serial adapter_ (a.k.a FTDI adapter). From then on, Follow the [Tutorial by SouthQuay](http://www.southquay3d.com/index.php?route=news/article&news_id=9)

The tutorial does not clearly explain how to connect the FlightController "Main Port" to the _USB to serial adapter_. On the [Eachine Racer Discussion](http://www.rcgroups.com/forums/showpost.php?p=33501323&postcount=4655), you'll find more details, including a photo that pictures the MainPort with the connector details.

Instead of using the suggested _CC3D bootloader HEX_, just grab the bootloader provided in the package _bl_coptercontrol.bin_. If you're working in windows, in the installation folder of dRonin, you'll find a subdirectory called firmware_XXXXXX, with the above mentioned file.

## Update the firmware

If you have note upgraded the bootloader, and are still with the original bootloader, you will have to upgrade the firmware from the original groundstation software. In other words, if openpilot was previously installed and the bootloader is still the openpilot one, you will have to upgrade the firmware from openpilot ground-station! This being said, the dRonin ground-station manages sometimes to flash the firmware even if the bootloader is not updated.

Assuming the bootloader is updated, flashing the firmware is easy: open dRonin ground-station, connect the FlightController and the computer through usb (applicable to CC3D, other FlightController may differ), go to [firmware] tab, click on **openFile** , select the firmware file (_fw_coptercontrol.tlfw_ for CC3D), click on flash. The firmware file is located together with the bootloader file. 

If you have powered the flightcontroller from the aircraft battery, chances are that it is already booted, you would then have to click on **halt** in order to release the **openFile ** button.

If the bootloader cannot be detected, disconnect and reconnect the usb cable while the process is waiting for the bootloader (unplug also the aircraft battery if need be)

For more details see [[Flashing firmware]]

# Setup Wizard

For setting up a multirotor there is a setup wizard that will help with many of the steps. This can be activated by selecting "Vehicle Setup Wizard" from the "Tools" menu. This wizard should walk you through the following steps:

* Configure the input type (may not perform automatically for all FlightControllers)
* Calibrate the board when level
* Select the airframe type which sets up the number of outputs
* Set the minimal pulse duration for the outputs
* Save those settings to the board

If you are using a FlightController that says it does not support configuring the input type, please do this manually (see instructions for your particular FlightController). After saving this, please power cycle the FlightController.

If your vehicle type isn't listed, you'll need to use a [[Custom Frame Type]].

# Radio wizard

First apply external power to the flight controller.  Then, select "Radio Setup Wizard" from the "Tools" menu, which will guide you through detecting the sticks and calibrating your inputs.

If the flight controller hangs during radio calibration and disconnects from the ground-station, chances are that your bootloader needs to be updated. Alternatively you may try to only use 5 input channels (PWM or PPM).

Go to the [FlightData) tab, move the aircraft and check that the display updates correctly. If not proceed to attitude setup

Get back to [Configuration] > [input]

In the [flight mode switch settings] tab:
If you have only 4 channels activated you will not be in a position to select flight modes "on the fly", hence only one flight mode will be available.
If you have a 5 channels setup you will normally have a switch that will allow to toggle between flight modes.

* No switch (i.e One single available flight mode) : select "attitude", once the aircraft is setup you may switch to "horizon" which is a nice general purpose flight-mode.
* Two position switch (i.e 2 available flight-modes) : select "level" and "attitude"
* Three available flight modes : select "level", "attitude", "acro"

These flight modes will get you started.

in the [arming settings] tab:
In the drop down list define how the engines are armed. For instance if you select "roll-left". The engine will not respond to throttle inputs (i.e will not spin) unless you put throttle at zero and move the roll stick to the left for one second. 
On the same screen, there is a delay option: the engines will be automatically disarmed if the throttle is cut for this specified duration.

# Attitude setup

Go to the [Configuration] tab.
* Start the 6 point calibration that will help the flight controller to understand "noose down", "noose up", "bank left", (etc)
* Finally, Perform the automatic level detection and automatic yaw detection.
* Click on save.
* Go back to the [Flight Data] tab and check that display updates correctly. (** Todo : screen capture **)

more details in [[Level Triming|Level-Triming]] and [[OnlineHelp: Attitude]]

# First flight

Before installing propellers, please test that everything appears to be working correctly. At this point, when looking at the [[System Health Gadget]] (** Todo : screen capture **) on the main display, everything should be green.

The default arming position from the setup wizard is roll left and low throttle for one second. This should cause the status LED on the flight controller to begin blinking twice per second. As you apply throttle, the motors should all come on and respond as you expect when tilting the frame or pushing on the sticks.

Once you have verified everything seems sensible, you are ready to install propellers and have your first flight.  Good luck.

# Calibration

After your first flight, you can get serious about the calibration. This is more important if you intend to try navigation. For simpler applications, simply using the levelling procedures previously described is sufficient.

[[Autotune]] is the best way the get you started, it will provide you with accurate PIDs.

Once your PIDs are tuned, adjust:
- Full stick rate : this determines in acro mode the rotation speed, for instance a Roll Full stick rate of 360° means that the aircraft will perform a full roll within in a second when full stick is applied. This setting can be found under [Configuration Tab] / [stabilization] / [Basic] screen
- Full stick angle : this determines in attitude mode the maximum angle allowed for all three axis. The default setting of 35° is for sedate flying. This setting can be found under [Configuration Tab] / [stabilization] / [advanced] screen

Here is a video showing demonstrating how to get started:
[![Calibration demonstration](http://b.vimeocdn.com/ts/465/487/465487122_640.jpg)](https://vimeo.com/87430180)

For more info : [[GCS User Guides]]


**TODO **

Support for other type of aircraft not documented yet, as a starting point try these...
* [[Plane-Tips-and-Tricks]]
* [[User Guide: Configuring fixed wing autonomous flight]]
