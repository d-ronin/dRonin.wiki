![dRonin Logo](https://github.com/d-ronin/dRonin/blob/next/branding/gcs_logo_256.png?raw=true)

dRonin is an autopilot/flight controller firmware for flight controllers in the OpenPilot/Tau Labs family. It's aimed at a variety of use cases: acro/racing, autonomous flight and vehicle research.

As of December 2015, dRonin is in being actively developed. dRonin seeks to improve acro/racing performance and autotuning on all targets, and push forwards with better autonomous flight and navigation functionality.

## Getting started
 * **Download the latest preview release of dRonin [here](https://github.com/d-ronin/dronin/releases)**
 * The best place to to ask questions and engage with the community is on IRC [#dronin on freenode.net](https://webchat.freenode.net/?channels=#dronin).
 * A guide for getting started flying can be found [[here|Configuring-your-new-board-for-basic-flight]].
 * A great "getting started" video can be found [[here|http://vimeo.com/86279413]]
 * To follow the cutting edge, [[set up a development environment|Development Environments]] and build from the "next" branch. Do not walk on the cutting edge unless you know what you are doing.
 * For instructions on using the [Tau Labs Android GCS](https://play.google.com/store/apps/details?id=org.taulabs.androidgcs&hl=en) please see the [[Android Users Guide]].
 * Having problems with the GCS on Windows with Intel graphics? Look [here](https://github.com/d-ronin/dronin/wiki/Running-the-GCS-on-non-OpenGL-2.1-capable-systems)
 * [[FAQs]]
 * [Forum](https://groups.google.com/forum/#!forum/dronin)
 * If you'd like to help us build a web site, please visit the [dRonin Web Site planning wiki](https://github.com/d-ronin/d-ronin.github.io/wiki)

## Flight Controllers that can run dRonin
[[Choosing a flight controller for dRonin]]

### STM32F4 Controllers
These boards support all features (subject to hardware limitations).
* [BrainFPV](http://brainfpv.com/) Small and light with integrated OSD
* [AeroQuad32](http://aeroquad.com/showwiki.php?title=AeroQuad32-Flight-Control-Board-v2)
* [[Sparky2]] - more powerful version of Sparky1 with integrated radio.
* [[Revolution|RevoMini]] - OpenPilot Revolution board.
* [Quanton](http://www.quantec-networks.de/shop/en/quanton/1/quanton-flight-control-rev.-1) - Powerful platform with large amounts of connectivity including 8 PWM in and 8 PWM out, and four serial ports.
* [Gemini](http://www.team-blacksheep.com/products/prod:gemini) - Mini FPV hex racer from Team Black Sheep that uses the Colibri flight controller, a derivative of the Quanton

### STM32F3 Controllers
These boards support all features except PicoC scripting (subject to hardware limitations).
* [Lumenier LUX](http://www.getfpv.com/lumenier-lux-flight-controller.html) F3 based flight controlled for FPV racing.
* [[Sparky]] - Small single sided flight controller. Fully supported.
* [[Discovery F3 (Flying F3)|Creating-a-FlyingF3-from-scratch]] - cheap (<15$) commercially available STM32F3 based platform system.  Typically requires a shield to break out the connectors or some manual wiring. Capable of RTH and PH. Informally supported.

### STM32F1 Controllers
These boards support only a limited feature set. Navigation is not supported.
* [[OpenNaze/Naze32|OpenNaze Naze32]] - Popular platform, basic support, can't yet be flashed from GCS. dRonin also works on Naze32-based brushed flight controllers such as the Quanum Pico/Micro Scisky32.
* [CC3D](http://www.openpilot.org/products/openpilot-coptercontrol-platform/) - Popular older platform.

## Developer Documentation ##
* Schematics and board layouts for open source hardware designs are available in [/flight/targets/](https://github.com/d-ronin/dronin/tree/next/flight/targets)
* [[Developer Documentation|Development-Developer-Documentation]]
* [[Creating a bug report]]