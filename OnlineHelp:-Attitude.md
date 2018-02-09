These steps are used to help calibrate your system. I typically perform them via USB since they get a lot of data, but they can be performed via radio link too.

![ConfigurationScreenShot](https://i62.servimg.com/u/f62/12/35/05/80/online10.png)

# Six point calibration

**This method is not critical or needed for simply hovering LOS or FPV. It is important though for navigation.**

This procedure is used to calculate the scale and bias for both the accelerometer and magnetometer. For the magnetometer in particular, you should have the board assembled in the final configuration on your airframe and the calibration should be performed away from any metal or magnetic sources.

To perform six point calibration:
1. Click start in the "Six point calibration" group 
1. Position the airframe as instructed by the diagram
1. Click save position. Hold it as still as possible while it collects the data (progress bar scrolls).
1. Repeat for each of the six positions of the airframe (as if placing it on the sides of a cube)
1. Click the save button at the bottom of the window.

# Leveling

After performing the six point calibration, you also want to accurately set the level angle. This is very important for even just LOS flight if you want it to hover level.

1. Get the airframe as level as possible. But honestly, don't worry about the last degree - you'll never get it perfect.
1. Click Start in the "Automatic level detection" window
1. Wait until all the data is collected.
1. Click the save button at the bottom of the window.

# Automatic yaw detection

This is predominantly used for planes where the mechanical mounting of the board in the frame might not be as precise. If you have a multirotor frame with mounting holes you might prefer to type the exact angle in the top bar with the board rotation settings. If you do, please **make sure you get it the right way round** and check things on the PFD. However, this mechanism will work for multirotors too.

1. Place the airframe with the nose tilted forward, ensuring there is no roll at all.
1. Click Start in the "Automatic yaw detection" box.
1. Click the save button at the bottom of the window.