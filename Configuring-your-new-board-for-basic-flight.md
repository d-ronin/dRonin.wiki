The following page describes how to install the dRonin firmware and how to configure your board (FlightController) for your first flight.

**Vocabulary**
* FlightController : the electronic device mounted in the aircraft. Such device can be a CC3D, Naze32, etc.. Sometime the flight-controller is called "target".
* GCS (a.k.a Ground Station) : the software loaded on your computer, laptop or even android device and used to setup the flight-controller.
* Aircraft  : the vehicle (quadcopter, plane, etc.) the flight-controller is installed in.
* more [[Vocabulary & Concepts]]...

Once your have a dRonin compatible FlightController, it is time to get it configured and ready for flight. Please follow the steps in this section carefully and with attention to detail. 

**Please remove all propellers from the Aircraft before beginning this portion.**

Here is a video showing demonstrating how to get started (unlike the author, remove the propeller!):
[![Setup wizard demonstration](http://b.vimeocdn.com/ts/463/902/463902305_640.jpg)](https://vimeo.com/86279413)

# Get dRonin for your FlightController

Download the the latest dRonin release from [here](https://github.com/d-ronin/dRonin/releases). The downloaded release contains the GCS, as well as the firmware and bootloader files for all supported FlightControllers.

Here is a small [video](http://raemin.free.fr/dRonin/UpgradingCC3DwithdRonin.htm) that illustrates how to perform the upgrade on a CC3D previously loaded with an old dRonin. Same idea with [video](http://raemin.free.fr/dRonin/FlashSparkyControllerWithDRonin.htm) that illustrates how to perform the upgrade on an "out of the box" sparky flightcontroller. As shown in these tutorials, the upgrade is easy, but read the following detailed instructions firts!

## Connect to the Bootloader

In order to update the firmware or bootloader, it is necessary to connect the GCS to the bootloader. Use the following steps to do so:

1. Disconnect your FlightController from power and USB
2. In the Firmware tab in the GCS, click to on **Rescue**
3. Connect your FlightController to USB. The GCS should detect your FlightController allowing you to update the firmware, bootloader, and to erase setting, as described below.

Instead of disconnecting your FlightController, it is also possible to connect to the bootloader from the GCS by clicking on Halt in the Firmware tab. This will only work if the FlightController is currently connected to the GCS.

If the bootloader cannot be detected, disconnect and reconnect the USB cable while the process is waiting for the bootloader (also unplug the aircraft battery if need be).

## Update the Firmware

If you have not upgraded the bootloader, and are still with the original bootloader, you will have to upgrade the firmware from the original groundstation software. In other words, if OpenPilot or Tau Labs was previously installed and the bootloader is still the OpenPilot or Tau Labs one, you will have to upgrade the firmware from OpenPilot or Tau Labs  GCS! This being said, the dRonin GCS sometimes manages to flash the firmware even if the bootloader is not updated. See below for instructions on how to update the bootloader.

Assuming the bootloader is updated, flashing the firmware is easy: open the dRonin GCS and connect to the bootloader (see above). In the Firmware tab, click on **Open File** , select the firmware file (e.g. **fw_**coptercontrol.tlfw for CC3D), click on **Flash**.

For more details see [[OnlineHelp: Uploader Plugin]]

## Optional: Update the Bootloader

The bootloader is what manages the hardware, hence without a bootloader the USB port is usually not working, uploading the bootloader consequently requires a direct access to the controller chip, usually through a serial connection. Fortunately, most boards do already have a bootloader installed and you can either try to make dRonin software work with it as it is or even ask dRonin to use this bootloader so as to load a firmware that will overwrite the bootloader.

dRonin is shiped with "Bootloader-Uploader" firmwares.  You can simply flash these using the GCS. Follow the firmware update procedure (see above) and instead of uploading a regular firmware just upload "bu_whatever.tlfw" (e.g. **bu_**coptercontrol.tlfw for a CC3D) and click on **Boot**. This firmware will flash the bootloader. **Wait until all LEDs of the FlightController turn off. Disconnecting your FlightController during the bootloader update will result in a broken bootloader and your FlightController needs to be restored (see below)**. After this, you can rescue and install normal firmware.

That's obviously the most convenient and easy way to modify the bootloader. If you've broken the bootloader or if you want to revert back to the original bootloader, or if the Bootloader-uploader method failed, here is how to do-it : [[User Guide: Updating The Bootloader]]

## Erase Old Settings (Optional)

In some cases, it can happen that the settings partition becomes full, which results in a FlightController that either doesn't boot or it is not possible to save settings. To fix it, erase the settings partition as follows: Connect to the bootloader from the GCS (see above), and in the **Partition Browser** right-click on the **Settings** partition and select **Erase**. After that, the FlightController should boot normally. If it still doesn't work, you may need to update the bootloader before erasing the Settings partition, see instructions above on how to do so.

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
If you have a 5 channel setup you will normally have a switch that will allow you to toggle between flight modes.

* No switch (i.e One single available flight mode) : select "attitude", once the aircraft is setup you may switch to "horizon" which is a nice general purpose flight-mode.
* Two position switch (i.e 2 available flight-modes) : select "level" and "attitude"
* Three available flight modes : select "level", "attitude", "acro"

These flight modes will get you started.

In the [arming settings] tab:
The selections in the drop down list define how the engines are armed. For instance if you select "roll-left", the engine will not respond to throttle inputs (i.e will not ARM/will not spin) unless you put throttle at zero and move the roll stick to the left for one second. 
On the same screen, there is a delay option: the engines will be automatically disarmed if the throttle is cut for this specified duration.

# Attitude setup

Go to the [Configuration] tab.
* Start the 6 point calibration that will help the flight controller to understand "nose down", "nose up", "bank left", (etc)
* Finally, Perform the automatic level detection and automatic yaw detection.
* Click on save.
* Go back to the [Flight Data] tab and check that display updates correctly. (** Todo : screen capture **)

more details in [[Level Triming|Level-Triming]] and [[OnlineHelp: Attitude]]

# First flight

Before installing propellers, please test that everything appears to be working correctly. At this point, when looking at the [[System Health Gadget]] on the main display, everything should be green. You can click on any errors to see more detail and suggested actions.

[[images/systemhealth.png]]

The default arming position from the setup wizard is roll left and low throttle for one second. This should cause the status LED on the flight controller to begin blinking twice per second. As you apply throttle, the motors should all come on and respond as you expect when tilting the frame or pushing on the sticks.

Once you have verified everything seems sensible, you are ready to install propellers and have your first flight.  Good luck.

# Calibration

After your first flight, you can get serious about the calibration. This is more important if you intend to try navigation. For simpler applications, simply using the leveling procedures previously described is sufficient.

[[Autotune]] is the best way the get you started, it will provide you with accurate PIDs.

Once your PIDs are tuned, adjust:
- Full stick rate : this determines the rotation speed in acro mode.  For instance a Roll Full stick rate of 360° means that the aircraft will perform a full roll within in a second when full stick is applied. This setting can be found under [Configuration Tab] / [stabilization] / [Basic] screen
- Full stick angle : this determines the maximum angle allowed for all three axis in attitude mode. The default setting of 35° is for sedate flying. This setting can be found under [Configuration Tab] / [stabilization] / [advanced] screen

You may see on videos that temperature calibration is often performed. Please note that this calibration is not recommended as the algorithm does now already include some automatic compensation. There is no benefit for a newcomer to venture into this calibration that provides more trouble than benefits when not performed "by the book".

Here is a video showing demonstrating how to get started:
[![Calibration demonstration](http://b.vimeocdn.com/ts/465/487/465487122_640.jpg)](https://vimeo.com/87430180)

For more info : [[GCS User Guides]]

# Tips for Future Success
* Mouse over controls in GCS to read tooltips. These contain a lot of extra information explaining what things do and/or how they work!


**TODO **

Support for other type of aircraft not documented yet, as a starting point try these...
* [[Plane-Tips-and-Tricks]]
* [[User Guide: Configuring fixed wing autonomous flight]]