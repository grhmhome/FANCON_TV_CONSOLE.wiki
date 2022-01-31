Here is a guide on how to make a TV console. The instructions below are meant for Pico8 and this guide assumes you know how to use the Linux terminal. I might add a more beginner friendly tutorial later. [https://www.lexaloffle.com/]


# Parts list:

First, you will need a Raspberry Pi, such as the 3B+. Also, you will need a 3d printer, access to one, or have someone print you the files. The files you will need are the base and shell files located in the floppydrive folder. You will also need an external USB floppy drive [https://www.amazon.com/External-Portable-Windows-Dustproof-Scratch-Resistant/dp/B00WSW1YXA/], some usb extenders for the front controller ports, power cable, and some blank floppies. If you plan on using a CRT TV, get a compatible composite cable.

I recommend you print the console laying flat with supports. I use the support paint tool in Prusaslicer, but make sure you have supports enabled.

# Software side of things:
You will need to purchase a copy or download a already purchased copy of Pico8.
Currently, I'm using Retropie, but I have configured the system to boot directly into the terminal instead of Emulationstation. I'd recommend enabling SSH and copying the PICO8 directory over to your home directory. You could copy your Pico-8 directory to your /boot partition on your Micro-SD card then copy it to your home directory. You will also want to create a file or copy the autorunpico8.sh file over to your home directory. Use chmod +x to make it an executable. Put a floppy disk into your USB floppy drive and check to see if it reads it. Type sudo fdisk -l to see what it might be. On my system, my floppies are set as /dev/sda, but your system might be different. Change the file paths in autorunpico8.sh to work with your system. After that, you can use SSH to copy your games over to your floppy or you can use a separate floppy drive on another machine/. Also, you will need to edit rc.local to run the file autorunpico8.sh everytime you boot your system. Make sure you edit your file paths accordingly. Once everything is done, you should be able to restart your system and it should load Pico8 and boot the games off of floppy.

# Pi 4
If you want to use a Raspberry Pi 4, you can, but people are having issues with using the Pi 4 with CRT televisions. If you don't plan on using a CRT television then a Pi 4 should work. Also, you would want to use the 64 bit version of Pico8.