1. Buy an [STM32F3Discovery](http://www.digikey.com/product-search/en?x=0&y=0&lang=en&site=us&KeyWords=stm32f3discovery)
2. [Buy a shield], [[make your own|Discovery-F3-what-this-is-about]], or [wire it directly](https://github.com/d-ronin/dRonin/blob/next/flight/targets/flyingf3/hw/pinout.txt).
3. [[Flash the bootloader|User Guide: Updating The Bootloader]]
4. [[Flash the firmware|Flashing-firmware]]

Attention: The Discovery F3 board needs to be set up properly for the HSE clock to work:
– SB12 closed, SB17 open, R33 removed
– SB18, R32, C22, C23, X2 = don't care
(thx ala42 for pointing this out)

You now have a fully functional FlyingF3. Enjoy!