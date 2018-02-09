This is used when one wants to directly take a transmitter channel and route it to a board output. This is useful, for example, when using a digital or PPM receiver that doesn't make channels directly available.

1. Map the input channel you want to one of the Accessory channels. This can be done during the input wizard process or aftewards manually. Either way you should get something that looks like this:
![Input configuration](images/howto-passthrough-input.png) Note the Accessory0 mapping.

2. Configure the output channel range you want to use. This means setting the min, max and neutral values. If you were trying to directly map a PPM channel you can use the identical min, max and neutral values from the input page. Otherwise, set the values as you like and check them with "Test Outputs".

3. Go to [Vehicle] modify the mixer type from "multirotor" to "custom", select the desired output channel (one not used by the motors obviously), modify the type to "servo" and define the input. For instance if accessory 0 is supposed to activate channel 5, you set Acc0 column to 128. Note that scale is from 0 to 128, hence 128 means 100% of acc0 input is forwared to channel5.

![Mixer configuration](https://i62.servimg.com/u/f62/12/35/05/80/howto-10.png)
