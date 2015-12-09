![dRonin Logo](https://github.com/d-ronin/dRonin/blob/next/branding/gcs_logo_256.png?raw=true)
dRonin is an autopilot/flight controller firmware for flight controllers in the Tau Labs/OpenPilot family. It's aimed at a variety of use cases: acro/racing, autonomous flight and vehicle research. dRonin is production ready and released under the GPL.

## Getting started
 * **Download the latest preview release of dRonin [here](https://github.com/d-ronin/dronin/releases)**
 * The best place to to ask questions is on IRC [#dronin on freenode.net](https://webchat.freenode.net/?channels=#dronin).
 * A guide for getting started flying can be found [[here|Configuring-your-new-board-for-basic-flight]].
 * A great "getting started" video can be found [[here|http://vimeo.com/86279413]]
 * To follow the cutting edge, build from the "next" branch. Do not use these unless you know what you are doing. Builds will soon be available.
 * For instructions on using the [Tau Labs Android GCS](https://play.google.com/store/apps/details?id=org.taulabs.androidgcs&hl=en) please see the [[Android Users Guide]].
 * Having problems with the GCS on Windows with Intel graphics? Look [here](https://github.com/d-ronin/dronin/wiki/Running-the-GCS-on-non-OpenGL-2.1-capable-systems)
 * [[FAQs]]

## Flight Controllers that can run dRonin

### Fully supported STM32F4 boards
* [BrainFPV](http://brainfpv.com/) Small and light with integrated OSD
* [AeroQuad32](http://aeroquad.com/showwiki.php?title=AeroQuad32-Flight-Control-Board-v2)
* [[Sparky2]] - more powerful version of Sparky1 with integrated radio.
* [[RevoMini|RevoMini]] - OpenPilot board.
* [Quanton](http://www.quantec-networks.de/shop/en/quanton/1/quanton-flight-control-rev.-1) - Powerful platform with large amounts of connectivity including 8 PWM in and 8 PWM out, and four serial ports.
* [Gemini](http://www.team-blacksheep.com/products/prod:gemini) - Mini FPV hex racer from Team Black Sheep that uses the Colibri flight controller, a derivative of the Quanton

### Fully supported STM32F3 boards
* [[Sparky]] - Small single sided flight controller.

### Limited support
* [CC3D](http://www.openpilot.org/products/openpilot-coptercontrol-platform/) - Older STM32F1 based platform.  Legacy support and not recommended for new designs.
* [[OpenNaze/Naze32|OpenNaze Naze32]] - Popular STM32F1 platform, basic support, can't yet be flashed from GCS.
* [[Discovery F3 (Flying F3)|Creating-a-FlyingF3-from-scratch]] - cheap (<15$) commercially available STM32F3 based platform system.  Typically requires a shield to break out the connectors or some manual wiring. Capable of RTH and PH.

Schematics and board layouts for open source hardware designs are available in [/flight/targets/](https://github.com/d-ronin/dronin/tree/next/flight/targets).

## Developer Documentation ##
* [[Developer Documentation|Development-Developer-Documentation]]
* [[Creating a bug report]]