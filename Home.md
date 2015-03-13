# To get the device to should up in android studio in windows:
1. Get usb driver they provide on the chipsee disc that came with the screen.
2. Disable driver integrity checks. 
   *To do this, open a run window and type: bcdedit /set nointegritychecks ON and then restart the computer. 
   *After this you should be able to install the driver (through device manager -> update driver -> browse local
    machine -> find the extracted files) even though it won't like it. 
   *NOTE: To return to normal afterwards just enter the same command but set it to OFF. 
**NOTE: This can also be done with the advanced boot options menu of windows (different for win 7 and 8)