![dRonin Logo](https://github.com/d-ronin/dRonin/blob/next/branding/gcs_logo_256.png?raw=true)
# dRonin wiki
Ported from Tau Labs wiki.

## Targets that run dRonin

This is a partial list of targets (flight controllers) that run the dRonin software stack.

### Full support STM32F4 boards
* [BrainFPV](http://brainfpv.com/) Small and light with integrated OSD
* [AeroQuad32](http://aeroquad.com/showwiki.php?title=AeroQuad32-Flight-Control-Board-v2)
* [[Sparky2]] - more powerful STM32F4 version of Sparky with integrated radio. Capable of altitude hold, RTH and PH and navigation. [more information here](http://buildandcrash.blogspot.com/2014/08/sparky-20-and-taulink.html)
* [[RevoMini|RevoMini]] - OpenPilot board.
* [Quanton](http://www.quantec-networks.de/shop/en/quanton/1/quanton-flight-control-rev.-1) - powerful platform with large amounts of connectivity including 8 PWM in and 8 PWM out, and four serial ports. Fully navigation capable.
* [Gemini](http://www.team-blacksheep.com/products/prod:gemini) - mini FPV hex racer from Team Black Sheep that uses the Colibri flight controller, a derivative of the Quanton

### Full support STM32F3 boards
* [[Sparky]] - small single sided flight controller. Capable of altitude hold, RTH and PH. [more information here](http://buildandcrash.blogspot.com/2013/05/sparky-testing-and-building-no-crashing.html)

### Limited support
* [[Discovery F3 (Flying F3)|Creating-a-FlyingF3-from-scratch]] - cheap (<15$) commercially available STM32F3 based platform system.  Typically requires a shield to break out the connectors or some manual wiring. Capable of RTH and PH.
* [CC3D](http://www.openpilot.org/products/openpilot-coptercontrol-platform/) - Older STM32F1 based platform.  Legacy support and not recommended for new designs.
* [[OpenNaze/Naze32|OpenNaze Naze32]] - Popular STM32F1 platform, basic support, can't yet be flashed from GCS.

Schematics and board layouts for open source hardware designs are available in [/flight/targets/](https://github.com/d-ronin/dronin/tree/next/flight/targets).

## Getting started

 * **Download the latest preview release of dRonin [here](https://github.com/d-ronin/dronin/releases)**
 * The best place to to ask questions is on IRC(freenode.net #dronin).
 * A guide for getting started flying can be found [[here|Configuring-your-new-board-for-basic-flight]].
 * A great "getting started" video can be found [[here|http://vimeo.com/86279413]]
 * To follow the cutting edge, build from the "next" branch. Do not use these unless you know what you are doing. Builds will soon be available.
 * For instructions on using the [Tau Labs Android GCS](https://play.google.com/store/apps/details?id=org.taulabs.androidgcs&hl=en) please see the [[Android Users Guide]].
 * Having problems with the GCS on windows on an intel graphics based PC? Look [here](https://github.com/d-ronin/dronin/wiki/Running-the-GCS-on-non-OpenGL-2.1-capable-systems)
 * [[FAQs]]


## Developer Documentation ##
* [[Developer Documentation|Development-Developer-Documentation]]
* [[Creating a bug report]]
