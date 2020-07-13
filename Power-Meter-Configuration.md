## Installed Packages - Necessary
- `sudo pip3 install ThorlabsPM100`
- `sudo pip3 install python-usbtmc`
- `sudo pip3 install pyusb`

Be sure to use sudo pip3 install, otherwise the packages will not be accessable by Python 3.

## Process for Configuration - Critically Important
- Open a terminal
- `ls -l /dev`
- Find usbtmc0
- Permissions need to be changed, so that it can be accessed by the program without using sudo command
- Open a text editor with a sudo command
- Find the rules file, in my case, on a Raspberry Pi it was: /etc/udev/rules.d/99-usbftdi.rules
- Add this line to the text file `SUBSYSTEM=="usb", ATTRS{idVendor}=="1313", MODE="0666"`
Note: idVendor will be the number of the device, in this case I found it in Chris McRaven's power meter code.
- Save and reboot
- Program should then run without the need for sudo command

### Program Modification - Unnecessary
Turns out that the file doesn't need to be changed, the port permissions just need to be changed, this process is unneeded.
- Open a terminal
- Type `cd` followed by the location of the file that you want to alter to allow it to interact with the usb port
- `ls -l`
- `chmod a+x PowerMeterCode.py`
- `ls -l /dev`
- `sudo chmod 666 /dev/usbtmc0`
- This should appropriately alter the files
