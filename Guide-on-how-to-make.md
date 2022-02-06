Here is a guide on how to make a TV console that takes 3.5" floppies. The instructions below are meant for PICO8 and TIC80 and this guide assumes you know how to use the Linux terminal. I might add a more beginner friendly tutorial later. This is a work in progress guide and might have incomplete information, spelling, or grammatical errors.


# Parts list:

First, you will need a Raspberry Pi, such as the 3B+. Also, you will need a 3d printer, access to one, or have someone print you the files. The files you will need are the base and shell .stl files located in the /floppydrive folder. You will also need an external USB floppy drive [https://www.amazon.com/External-Portable-Windows-Dustproof-Scratch-Resistant/dp/B00WSW1YXA/], some usb extenders for the front controller ports, power cable, and some blank floppies. If you plan on using a CRT TV, get a compatible composite cable.

I recommend you print the console laying flat with supports. I use the support paint tool in Prusaslicer, but make sure you have supports enabled.

# Software side of things:
You will need to purchase a copy or download an already purchased copy of Pico8. Pico 8 is property of Lexaloffle Games. [https://www.lexaloffle.com/pico-8.php] You will need to download the latest version of TIC80 for the Raspberry Pi. At the time of writing this guide, tic80-v0.90-rpi.deb is the latest version at the moment. [https://github.com/nesbox/TIC-80/releases] Copy both TIC-80 and Pico 8 to your boot partition. In your boot partition, make a blank file called ssh to enable ssh. If you plan on using WiFi, create a wpa_supplicant.conf file and put it in your boot partition.
More information here: https://retropie.org.uk/docs/Wifi/

You will also want to copy the bash script, run.sh, the image booterror.png, and the Plymouth theme to your /boot partition as well.

# Retropie

If you are using ssh, you will want to disable Emulationstation by going into /home/pi/RetroPie-Setup and running retropie_setup.sh as a superuser.
Under configuration and tools, change autostart to boot to console (auto login as pi). You will then want to copy your pico-8 directory under /boot to your /home/pi/ directory by using cp -r pico-8 /home/pi/
Tic80.deb just needs to be installed by using dpkg.

Install FIM by typing sudo apt install fim. Copy booterror.png to your home directory and copy the Plymouth theme to /home/pi/RetroPie/splashscreens/
with retropie-setup.sh from earlier, you can change the Plymouth splash screen in splashscreen settings.

After that you will want to check to see if your floppy drive is being detected. Put a floppy into the drive and type sudo fdisk -l. This will list your drives. For example, it shows my floppies being mounted under /dev/sda. Now you will want to add a new script that will autostart every-time the device is turned on. This script will be located in /usr/local/bin/ called run.sh. Copy the script run.sh from /boot to /usr/local/bin as a superuser
Modify run.sh if your floppies aren't listed as /dev/sda - It is important to modify your paths in this script if any the paths are different. Make a new directory in /media/floppy - This will be the main directory where the floppies will be mounted.

Finally, you will also need to modify rc.local in /etc/ to execute run.sh

# End

If you have done everything correctly and if I haven't missed any important information, your console will look for a TIC-80 game on 3.5" floppy, followed by a Pico 8 game, and if it finds neither, it will show a image asking you to reboot the console with a floppy inserted.

# Pi 4
If you want to use a Raspberry Pi 4, you can, but people are having issues with using the Pi 4 with CRT televisions. If you don't plan on using a CRT television then a Pi 4 should work. Also, you would want to use the 64 bit version of Pico8.