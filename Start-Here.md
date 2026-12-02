Welcome to the v1g2-t4s3 wiki!

Just some comments on how I edited the original and how to install the original or this version.

I used Grok Cursor (or whatever it is called now...Grok Build?) to edit the files and create a new firmware.bin for me to upload...that is the only change to the original code...so use the original other three .bin files as well as my firmware.bin.

BTW in the instructions on the original, it shows the V1 webpage incorrectly  If you look at the Wifi info when you connect, you will see the root page.

For me it was 192.168.242.1  

I edited this firmware so the band letters were bigger and LASER really gets your attention.

Enjoy, Let the original creator know if you like the project.

-----
The original project tells you how to install this code on your T4S3...I could not get that to work...this is how I installed the firmware.

---

I could not get either Arduino IDE or VSCode with PlatformIO to actually compile and or upload the code to the device. (Win11)

First note, if the T4S3 (I cannot speak for any other device) com port keeps appearing and disappearing...hold the BOOT button (side of rocker button closest to USB-C plug) while holding BOOT, press the RST button (next button after BOOT) and release, then release BOOT.  

I had to upload the .bin files in the firmware folder.  See below.

If you have a problem, you can always revert the device back to original if you upload the firmware.bin from here
https://github.com/Xinyuan-LilyGO/LilyGo-AMOLED-Series/tree/master/firmware
to address 0...as documented on that same above web page.

I used ESP Flash Download Tool from here to send the bins to the T4S3 https://www.espressif.com/en/support/download/other-tools

Select ESP32s3, developer mode, USB. (to revert back to original, use this program to send to address 0)

You may have luck using ESPConnect **https://thelastoutpostworkshop.github.io/ESPConnect**/ On the Brave browser (did not work on Edge for me) to look at the device partitions etc...I still uploaded all the bins with ESP Flash Download tool...but ESPConnect is great for looking at the partitions.

But I had to disconnect from ESPConnect to use the ESP Flash Download Tool, so I kept switching back and forth after each upload.

I uploaded one bin at a time useing ESP Flash Download Tool. If you look at the device with ESPConnect after uploading the partitions.bin, you can see where everything else goes. These partitions are different than the default one that came on the device.

bootloader.bin - 0x0
partitions.bin - 0x8000
firmware.bin - 0x10000
littleFS.bin (not SPIFFS) - 0x7F0000

Each file was sent one at a time, select the correct COM port...I used the default baud.

At the end of the uploads, hit the RST button (right side of rocker away from USB-C port, it should boot to the V1 'welcome' screen.

Good luck, seems to work fine.