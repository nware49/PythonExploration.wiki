## Installed Packages - Necessary
- `sudo pip3 install ThorlabsPM100`
- `sudo pip3 install python-usbtmc`
- `sudo pip3 install pyusb`

Be sure to use sudo pip3 install, otherwise the packages will not be accessable by Python 3.

## Process for Configuration - Critically Important
- Open a terminal
- `ls -l /dev`
- Find usbtmc0
- If the device is not pluged in or not recognized, usbtmc0 will not be there. Make sure it is there before continuing
- Permissions need to be changed, so that it can be accessed by the program without using sudo command
- Open a text editor with a sudo command
- Find the rules file, in my case, on a Raspberry Pi it was: /etc/udev/rules.d/99-usbftdi.rules
- Add this line to the text file `SUBSYSTEM=="usb", ATTRS{idVendor}=="1313", MODE="0666"`
Note: idVendor will be the id number of the supplier, in this case it is that of THORLabs, and I found it in Chris McRaven's ThorLabsPM100 Code.
- Save and reboot
- Program should then run without the need for sudo command

## How to Find the Device Info for a New Power Meter
- To find this information with a new device, open a terminal and enter the command ls /dev
- Make sure that you see usbtmc0
- Then enter the command lsusb
- Find the ThorLabs device
- There should be something that says `ID: 1313:1234` in the case of the PM16-120 it was `ID: 1313:807b`
- The last 4 numbers are a hexadecimal number
- In the Power Meter python code, the first four numbers will be the idVendor and the second four will be the idProduct.
- Enter these numbers in place of the existing ones. It should look something like `dev = finddev(idVendor=0x1313, idProduct=0x807b)`
- Now, you will need to convert the 4 digits of the idVendor number and the idProduct number from hexadecimal into base 10.
- In the case of 1313 and 807b, this converts into 4883 and 32891. I used an online converter.
- This will then go in the place of the existing instrument number in the instrument initialization line of code.
- Using 1313 and 807b as the id numbers, they convert to 4883 and 32891, so the instrument init line should look like `instr =  usbtmc.Instrument(4883, 32891)`
- This should successfully configure the Power Meter in python, it can then be used for data collection.

## Existing Power Meter Info:
PM100 - idVendor=0x1313, idProduct=0x8072, instr =  usbtmc.Instrument(4883, 32882)
PM16-120 - idVendor=0x1313, idProduct=0x807b, instr =  usbtmc.Instrument(4883, 32891)