dRonin supports many different flight controller boards. Which one you choose depends on your model, the capabilities you want, and your budget. You can build a quadcopter or a plane for less than $60 using the most affordable boards, or you can spend $100 on the flight controller alone.

#### To build a micro brushed multicopter

The easiest way to build a micro brushed multicopter is with a board that has integrated brushed motor drivers, and can run on 1S batteries (3.7V) without additional equipment. Some of these boards even integrate a radio receiver or transceiver. 

For the easiest build, you'll want a board with at least four integrated brushed motor drivers, unless you're using an external brushed motor driver. Your choices are many.  You can go with the Brushed Sparky2, which is the only brushed STM32F4 flight controller on the market. It supports all dRonin features including navigation if you add a GPS. If you want a more affordable board, like one of the numerous Naze32-based flight controllers listed below.

Here should be a brushed micro board comparison table.
* The [[Brushed Sparky2]] has an integrated OpenLRS 433MHz transceiver and STM32F4, as well as powerful FETs.
* The [[Quanum Pico/Micro Scisky32]] has an integrated DSM2 receiver and is very affordable.
* The [[BBB32]]
* The [[NANO-B-FC]]

There are others that should work, like the LulFro and the CJCMU integrated frame.

The very cheapest quadcopter you can build with dRonin is probably one based on the [[CJCMU Micro Quadcopter Controller]]

#### To build a brushless multicopter

While you can build a larger multicopter with a basic STM32F1 board like the Naze32 or CC3D, it is preferable that you use a STM32F4 or STM32F3 board for better performance and access to the full features of dRonin.

If you want to build an FPV multicopter, the BrainFPV is probably the best choice, as there is an integrated OSD. If you don't require the integrated OSD, two great boards are the Sparky2 and the Revolution. Of course, dRonin will work great on any of the supported STM32F4 boards.