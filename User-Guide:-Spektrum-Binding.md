If possible, it is much easier to use the traditional bind procedure your transmitter recommends with the satellite attached to a standard receiver... Binding satellite receivers can be a tricky process: the DSM satellite listens for special binding pulses on what's normally its serial output pin for a very short time after power is first applied. 

Note:
* you **MUST NOT** have USB powering the device during this process.  This affects critical power-up timing. 
* not all ports will work on all boards.  Some boards have ports with serial inverters for s.bus.  e.g. you can't use MainPort on a Revo.
* It will also not work on boards without a USB Sense connections such as FlyingF3 and FlyingF4

Start GCS with your controller connected. Go to [System tab], in the left pane go to [Browser] > [Hardware settings] and set the DSM bind value to a non-zero value (e.g. 9 for LemonRX dsmx satellites, see below for values that are known to work with various combinations of satellites and radios). Save your settings. 

Disconnect your USB cable. Connect battery to your ESCs to power the FlightController. On power up the LED on your satellite receiver should start blinking rapidly, indicating that it is in bind mode. If your satellite receiver LED does not start blinking, then it did not enter bind mode (check above mentioned notes).

If you successfully entered bind mode on the satellite receiver, go outside (away from concrete or metallic walls) and walk a few meters (3 meters approx.) away from the aircraft, power on your TX in bind mode and wait for the blinking LED to turn solid. Turn everything off, reconnect the USB and set the DSM bind value back to zero/autodetect. Power cycle the controller and then turn on your TX. The satellite receiver LED should be solid. If it blinks then it indicates that your TX was turned on before your controller - retry with the TX initially turned off. Enter the input configuration wizard and check if GCS responds to your TX controls. If not, then it indicates you need to experiment with port settings for the receiver

This is a list of known good combinations:
<table>
<tr>
<th>Transmitter</th>
<th>Satellite Receiver</th>
<th>Port setting</th>
<th>DSMxBind value</th>
<th>Result</th>
</tr>

<tr> <td>DX10t</td>  <td>LemonRX DSM2 Sat</td> <td>DSM2</td> <td></td> <td>9 channels</td> </tr>
<tr> <td>DX10t</td>  <td>LemonRX DSMX Sat</td> <td>DSMX</td> <td>9</td> <td>9 channels</td> </tr>

<tr> <td>DX8</td>  <td>Spektrum DSMX</td> <td>DSMX (11-bit)</td> <td>9</td> <td>8 channels</td> </tr>
<tr> <td>DX8</td>  <td>OrangeRX</td> <td>DSMX (11-bit)</td> <td>5</td> <td>8 channels</td></tr>
<tr> <td>DX8</td>  <td>LemonRX DSM2 Sat</td> <td>DSM2</td> <td>5</td> <td>8 channels</td></tr>
<tr> <td>DX8</td>  <td>LemonRX DSMX Sat</td> <td>DSMX</td> <td>5 ? (**)</td> <td>8 channels</td></tr>

<tr> <td>DX7</td>  <td>OrangeRX</td> <td>DSM2</td> <td>5</td> <td>7 channels</td> </tr>
<tr> <td>DX7</td>  <td>LemonRX DSM2 Sat</td> <td>DSM2</td> <td>2</td> <td>7 channels</td> </tr>
<tr> <td>Dx7s</td> <td>Spektrum DSMx</td> <td>DSMX(11-bit)</td> <td>9</td> <td>7 Channels</td> </tr>

<tr> <td>DX6</td>  <td>LemonRX DSM2 Sat</td> <td>DSM2</td> <td>4</td> <td>6 channels</td> </tr>
<tr> <td>DX6</td>  <td>LemonRX DSM2 Sat</td> <td>DSMX (10-bit)</td> <td>8</td> <td>6 channels</td> </tr>
<tr> <td>DX6</td>  <td>OrangeRX R110XL</td> <td>DSMX (10-bit)</td> <td>8</td> <td>6 channels</td> </tr>

<tr> <td>DX6i</td> <td>OrangeRX</td> <td>DSMX (10-bit)</td> <td>5</td> <td>6 channels</td> </tr>
<tr> <td>DX6i</td> <td>OrangeRX R100</td> <td>DSMX (10-bit)</td> <td>3</td> <td>5 channels</td> </tr>
<tr> <td>DX6i</td> <td>OrangeRX R100</td> <td>DSM2</td> <td>3</td> <td>5 channels</td> </tr>
<tr> <td>DX6i</td> <td>JR Remote Satellite Receiver</td> <td>DSM2</td> <td>5</td> <td>6 channels</td> </tr>
<tr> <td>DX6i</td> <td>Spektrum AR6210 receiver</td> <td>DSMX (11-bit)</td> <td>9</td> <td>6 channels</td> </tr>
<tr> <td>DX6i</td>  <td>LemonRX DSMX Sat</td> <td>DSMX</td> <td>9</td> <td>6 channels</td> </tr>

<tr> <td>Walkera Devo10 (*)</td>  <td>LemonRX DSMX Sat</td> <td>DSMX</td> <td>9</td> <td>12 channels</td> </tr>
<tr> <td>Walkera Devo7</td>  <td>LemonRX DSM2 Sat</td> <td>DSM2</td> <td>9 (**)</td> <td></td> </tr>
</table>

(*) With Deviation firmware 4.01<BR>
(**) As a general rule for LemonRX set DSMxBind value to 9 for DSMX and 5 from DSM2<BR>
The JR DSM2 is fully compatible with the Spektrum DSM2, so the settings should be identical. 	 	 
