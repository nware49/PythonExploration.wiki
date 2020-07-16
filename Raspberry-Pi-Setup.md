### Setup Process
- Download and install SD Card Formatter
- Use a Micro SD Card adapter to plug in the SD card to the computer
- Format the Micro SD Card in the FAT format
- Download NOOBS to a the device, extract the files to the SD Card
- When finished, extract the SD card and plug it into the Pi
- Plug in a power source, mouse, keyboard, and monitor to the Pi
- The monitor should yield the initial login screen
- Here you will install the recommended package
- Follow the steps for installation, this will take a while
- When finished, the Pi configuration tab will open, and you can set preferences like date and time, and change the password
- Used this site to set up the Pi: [https://www.raspberrypi.org/help/noobs-setup/2/](https://www.raspberrypi.org/help/noobs-setup/2/)

### These are the programs I downloaded in order to get the Raspberry Pi running
- SD Card Formatter - Used to initially format the 32GB micro SD card in the FAT format
- NOOBS v3.4.0 (New Out of the Box System)
- Recommended Package on the Internal Initial Setup Program - Raspbian

### Configuring Serial Ports
- Followed some instructions on this website [https://www.waveshare.com/wiki/2-CH_RS232_HAT](https://www.waveshare.com/wiki/2-CH_RS232_HAT)
- After rebooting, the serial ports could be found at /dev/ttySC0 and /dev/ttySC1, where SC0 is Channel 1 on the Pi and SC1 is Channel 2

### Pi IP Address
I can't remember what it was, it was 192.168. .49, but I don't know the third number.