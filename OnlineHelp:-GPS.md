These steps assume you have a compatible GPS... or Configured your UBX GPS as per the [TauLabs Instructions](https://github.com/TauLabs/TauLabs/wiki/Ublox-GPS-Configuration-for-Tau-Labs-FC)

Enabling the GPS on a board is fairly straightforward. 

 1. Assign a port to the GPS on the hardware page. For example with [[Sparky]] you can assign it to the FlexiPort: 
<br/>
![Enable GPS on hardware](images/howto-enable-gps-hardware.png)
<br/>
 2. Enable the GPS module: 
<br/>
![Enable GPS module](images/howto-enable-gps-module.png)
<br/>
 3. If needed you can set the baudrate for the GPS under the Misc tab. The default is 57600.
 4. Reboot

Then check your system health panel. If it worked correctly you should at least see a red box for GPS:

![GPS System Health](images/howto-enable-gps-systemhealth.png)

which indicates it is getting a valid stream of data from the GPS. Once you get a fix, then you should see it turn green. 
* A gray box means the GPS module is not running. This can happen if either 1 or 2 above did not work. Please confirm you are using a matching software and firmware version and try these steps again.
* A red "X" means that the GPS stream is not detected. This will most frequently happen because you are not using the UBX protocol _or_ the baudrate is not matched. Either way, you should check that you [configured your UBX GPS](Ublox-GPS-Configuration-for-Tau-Labs-FC)