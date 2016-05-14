**Note: this process requires a recent bootloader (0x83) due to delays from earlier bootloaders. It will also not work on boards without a USB Sense connections such as FlyingF3 and FlyingF4 **

# DSM Satellite Binding Quickstart

The DSM satellite listens for special binding pulses on what's normally its serial output pin for a very short time after power is first applied.

To bind:

1. Configure the hardware for binding mode
2. Disconnect all power (including battery power and USB).
3. Re-apply battery power.

This boots up the DSM radio so it is willing to listen for binding pulse, and at startup we send that bind pulse too.

Note that you **MUST NOT** have USB powering the device during this process.  This affects critical power-up timing.

Also note that not all ports will work on all boards.  Some boards have ports with serial inverters for s.bus.  e.g. you can't use MainPort on a Revo.

# Everything You've Wanted to Know About Binding, but was TL;DR:

Binding satellite receivers can be a tricky process, to find the combination of bind pulses and protocols that produces a good signal. This difficultly comes from the fact the protocol is not well documented, nor are the receivers. If possible, it is much easier to use the traditional bind procedure your transmitter recommends with the satellite attached to a standard receiver.

Start GCS with your controller connected. Go to [System tab], in the left pane go to [Browser] > [Hardware settings] and set the DSM bind value to a non-zero value (e.g. 3). Save your settings. 
Note: The DSM bind value and prototype (e.g. DSM2 or DSMX 10-bit) are not critical for this step - any combination of settings should be capable of getting your satellite receiver into bind mode.

Disconnect your USB cable. Connect battery to your ESCs to power the FlightController (ensure that the ESCs are connected to your board). On power up the LED on your satellite receiver should start blinking rapidly, indicating that it is in bind mode. 
Note : After connecting the receiver, If your satellite receiver LED does not start blinking, then it did not enter bind mode. One potential cause of this problem is bootloader latency. To enter bind mode, the satellite receiver needs to receive a series of pulses within approximately 100 ms of receiving 3.3V. Most boards can not separately control the VDD provided to the satellite receiver, and so it is important that the delay introduced by the bootloader and firmware loading is on the order of 100 ms or less .

If you successfully entered bind mode on the satellite receiver, power on your TX in bind mode and wait for the blinking LED to turn solid. Turn everything off, reconnect the USB and set the DSM bind value back to zero. Power cycle the controller and then turn on your TX. The satellite receiver LED should be solid. If it blinks then it indicates that your TX was turned on before your controller - retry with the TX initially turned off. Enter the input configuration wizard and check if GCS responds to your TX controls. If not, then it indicates you need to experiment with port settings for the receiver

This is a list of known good combinations:
<table>
<tr>
<th>Transmitter</th>
<th>Transmitter settings</th>
<th>Satellite Receiver</th>
<th>Port setting</th>
<th>DSMxBind value</th>
<th>Result</th>
</tr>

<tr> <td>DX10</td> <td></td> <td>Lemon Satellite</td> <td>DSM2</td> <td></td> <td>9 channels</td> </tr>
<tr> <td>DX8</td> <td>Frame rate DSMx</td> <td>Spektrum DSMX</td> <td>DSMX (11-bit)</td> <td>9</td> <td>8 channels</td> </tr>
<tr> <td>DX8</td> <td>Frame rate DSMx</td> <td>OrangeRX</td> <td>DSMX (11-bit)</td> <td>5</td> <td>8 channels</td></tr>
<tr> <td>DX7</td> <td></td> <td>OrangeRX</td> <td>DSM2</td> <td>5</td> <td>7 channels</td> </tr>
<tr> <td>DX7</td> <td></td> <td>Lemon</td> <td>DSM2</td> <td>2</td> <td>7 channels</td> </tr>
<tr> <td>DX6</td> <td></td>  <td>Lemon</td> <td>DSM2</td> <td>4</td> <td>6 channels</td> </tr>
<tr> <td>DX6</td> <td></td>  <td>Lemon</td> <td>DSMX (10-bit)</td> <td>8</td> <td>6 channels</td> </tr>
<tr> <td>DX6</td> <td></td>  <td>OrangeRX R110XL</td> <td>DSMX (10-bit)</td> <td>8</td> <td>6 channels</td> </tr>
<tr> <td>DX6i</td> <td></td>  <td>OrangeRX</td> <td>DSMX (10-bit)</td> <td>5</td> <td>6 channels</td> </tr>
<tr> <td>DX6i</td> <td></td>  <td>OrangeRX R100</td> <td>DSMX (10-bit)</td> <td>3</td> <td>5 channels</td> </tr>
<tr> <td>DX6i</td> <td></td>  <td>OrangeRX R100</td> <td>DSM2</td> <td>3</td> <td>5 channels</td> </tr>
<tr> <td>DX6i</td> <td></td>  <td>JR Remote Satellite Receiver</td> <td>DSM2</td> <td>5</td> <td>6 channels</td> </tr>
<tr> <td>DX6i</td> <td></td>  <td>Spektrum AR6210 receiver</td> <td>DSMX (11-bit)</td> <td>9</td> <td>6 channels</td> </tr>
<tr> <td>Dx7s</td> <td>Frame rate DSMx/ 11ms</td> <td>Spektrum DSMx</td> <td>DSMX(11-bit)</td> <td>9</td> <td>7 Channels</td> </tr>
</table>

The JR DSM2 is fully compatible with the Spektrum DSM2, so the settings should be identical. 	 	 
