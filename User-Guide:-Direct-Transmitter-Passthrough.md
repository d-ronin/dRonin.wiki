This is used when one wants to directly take a transmitter channel and route it to a board output. This is useful, for example, when using a digital or PPM receiver that doesn't make channels directly available.

1. Map the input channel you want to one of the Accessory channels. This can be done during the input wizard process or aftewards manually. Either way you should get something that looks like this:
![Input configuration](images/howto-passthrough-input.png) Note the Accessory0 mapping.

2. Configure the output channel range you want to use. This means setting the min, max and neutral values. If you were trying to directly map a PPM channel you can use the identical min, max and neutral values from the input page. Otherwise, set the values as you like and check them with "Test Outputs".

3. To assign an output channel directly to the Accessory0 you need to use the Object Manager and do this manually. Expand the Settings group, and then expand MixerSettings. For which ever channel you want to pass the channel to, set the mixer value for Accessory0 to 128.   If you used a different Accessory input select it appropriately.

![Mixer configuration](images/howto-passthrough-mixersettings.png)
