Ack! I "did something" and now when I plug in the Feather, it doesn't show up as a device anymore so I cant upload to it or fix it...

No problem! You can 'repair' a bad code upload easily. Note that this can happen if you set a watchdog timer or sleep mode that stops USB, or any sketch that 'crashes' your Feather

*     Turn on verbose upload in the Arduino IDE preferences
*     Plug in feather 32u4/M0, it won't show up as a COM/serial port that's ok
*     Open up the Blink example (Examples->Basics->Blink)
*     Select the correct board in the Tools menu, e.g. Feather 32u4 or Feather M0 (check your board to make sure you have the right one selected!)
*     Compile it (make sure that works)
*     Click Upload to attempt to upload the code
*     The IDE will print out a bunch of COM Ports as it tries to upload. During this time, double-click the reset button, you'll see the red pulsing LED that tells you its now in bootloading mode
*     The Feather will show up as the Bootloader COM/Serial port
*     The IDE should see the bootloader COM/Serial port and upload properly
