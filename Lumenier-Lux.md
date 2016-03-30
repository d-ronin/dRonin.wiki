#dfu-util method
If using in a build environment, run:  
```dfu-util -d0483:df11 -R -a 0 -s 0x08000000 -D build/ef_lux/ef_lux.bin```

If using a downloaded build, run:  
```dfu-util -d0483:df11 -R -a 0 -s 0x08000000 -D bl_lux.bin```

#Cleanflight Configurator method
Using the Cleanflight Configurator, flash: ```ef_lux.hex```