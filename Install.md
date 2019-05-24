This is how to install the custom firmware **RetroFW** on **LDK**:

First you need to prepare the SD card, i recommend to extract every additional external disk on your pc. So i formatted the sd card with SD card formatter <https://www.sdcard.org/downloads/formatter> It may appear the 3 partitions related with the sd card, just left the first one that appears, and select **quick format** and dont put any volume label, next just click on **Format**.

Now you are ready to install **RetroFW**, first download the stuff here: <https://github.com/retrofw/firmware/releases/download/1.2/RetroFW_v1.2.zip> Next extract these contents in any folder, like _Download_ folder, open the folder and  inside open the file **RetroGame_v2.1_B.bat** (it will open and close instantly, just few lines appears, dont worry)

Finally you need to write the software file in the SD using **Win32DiskImager** <https://sourceforge.net/projects/win32diskimager> Next open the program and select the **RetroFW.img** image file, remember to select the SD card device letter too and press write.

Thats it, the first boot on **LDK** will take more time due is expanding the SD memory (it will says current size 632 mb), next after reboot it will show the real size and it will be ready to use.

You can download some emulators/games here: 
<https://github.com/retrofw/firmware>
and here:
<https://rs97.bitgala.xyz/00.%20Ipk%20releases>

To install them i recommend you to place the desired **.ipk** files in the root of the internal SD card, then in the console open the **Explorer** app and load the **.ipk** to install it. (You may get an error like **pkg_get_installed_files: failed** dont worry, just exit and check if the game/emulator was installed).

**Note:** Most emulators requires to find the roms, if you are using an _external SD_ card you can access it in to the root of the system (previous of retrofw folder), next inside the **Media** folder there are two folders, the second one is your _external SD_ card.