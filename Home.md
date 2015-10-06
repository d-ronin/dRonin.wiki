# dRonin wiki

Ported from Tau Labs wiki.  Updates/cleanup to come.

## Targets that run Tau Labs

This is a partial list of targets(flight controller) that run the Tau Labs software stack.

* [[Flying F3|Creating-a-FlyingF3-from-scratch]] - cheap (<15$) commercially available STM32F3 based platform system.  Typically requires a shield to break out the connectors or some manual wiring. Capable of RTH and PH.
* [[Sparky]] - small single sided STM32F3 flight controller. Capable of altitude hold, RTH and PH. [more information here](http://buildandcrash.blogspot.com/2013/05/sparky-testing-and-building-no-crashing.html)
* [[Sparky2]] - more powerful STM32F4 version of Sparky with integrated radio. Capable of altitude hold, RTH and PH and navigation. [more information here](http://buildandcrash.blogspot.com/2014/08/sparky-20-and-taulink.html)
* [[RevoMini|RevoMini]] - OpenPilot STM32F4 based board.
* [[FlyingF4|Creating a FlyingF4 from scratch]] - STM32F4 based discovery board but needs a shield to provide sensors.
* [Quanton](http://www.quantec-networks.de/shop/en/quanton/1/quanton-flight-control-rev.-1) - powerful STM32F4 based platform with large amounts of connectivity including 8 PWM in and 8 PWM out, and four serial ports.  Fully navigation capable.
* [Gemini](http://www.team-blacksheep.com/products/prod:gemini) - mini FPV hex racer from Team Black Sheep that uses Colibri flight controller (derivative of Quanton).
* [Copter Control](http://www.openpilot.org/products/openpilot-coptercontrol-platform/) - Older STM32F1 based platform.  Legacy support and not recommended for new designs.

Schematics and board layouts for open source hardware designs are available in [/flight/targets/](https://github.com/TauLabs/TauLabs/tree/next/flight/targets).

## Getting started

 * **Download software [here](https://github.com/TauLabs/TauLabs/releases)**
 * Having problems with the GCS on windows on an intel graphics based PC? Look [here](https://github.com/TauLabs/TauLabs/wiki/Running-the-GCS-on-non-OpenGL-2.1-capable-systems)
 * A guide for getting started flying can be found [[here|Configuring-your-new-board-for-basic-flight]].
 * A great movie can be found [[here|http://vimeo.com/86279413]]
 * The best place to to ask questions is either on [irc](http://taulabs.org/webchat.html) (freenode.net #taulabs) or on the [forums](http://forums.taulabs.org).
 * For instructions on using the [Android GCS](https://play.google.com/store/apps/details?id=org.taulabs.androidgcs&hl=en)  please see the [[Android Users Guide]].
 * To follow the cutting edge development here are the builds from next.  Do not use these unless you know what you are doing.  [Next builds](http://jenkins.taulabs.org/artifacts/)
 * [[FAQs]]

## Developer Documentation ##
* [[Developer Documentation|Development-Developer-Documentation]]
* [[Creating a bug report]]
