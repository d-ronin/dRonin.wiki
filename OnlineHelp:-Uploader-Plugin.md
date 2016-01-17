The uploader plugin in used to flash firmware onto boards. It can also reboot the board after settings changes.

# Flashing Process
The basic process is:
* Start GCS
* Switch to Firmware tab
* Plug the board into USB
* Wait for telemetry connection to establish, a picture of the board will appear when this is complete
* Click Halt
* Click Open File, select the new firmware (.tlfw file)
* Click Flash, wait for the process to complete
* Click Boot

## Non-booting Board
* Unplug board
* Start GCS
* Switch to Firmware tab
* Click Rescue
* Plug the board into USB

To erase board settings:
* Under Partition Browser right click settings, choose Erase
* Click Boot

To flash new firmware:
* Click Open File, select the new firmware (.tlfw file)
* Click Flash, wait for the process to complete
* Click Boot