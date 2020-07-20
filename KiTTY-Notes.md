## Installation and Usage
- Download, unzip, and install KiTTY portable
- Open KiTTY, it should open the Configuration
- Select Serial on the Session tab
- Type the name of the port you would like to open
- Go to Serial under Connection
- Set the Baudrate (With Sensors)
- Turn off Flow Control (With Edgeport)
- Open Port

This applies to the Edgeport only, when there are devices involved, it is important to set the baudrate to match that of the sensor, otherwise messages will be gibberish. With sensors, do not turn off flow control. 
This can be done for as many ports as desired, simply open KiTTY again and repeat the process.

*IMPORTANT NOTE: If KiTTY has opened a port and is accessing a port, it CANNOT be accessed by another program, as it is in use. If attempting to run a Python program that involves a port with KiTTY currently accessing it, the program will not run.

## External Access to Raspberry Pi
- KiTTY can also be used to access the Raspberry Pi remotely, this can be helpful if the Pi is on ethernet but you do not have a monitor handy.
- The IP address of my RPi is 192.168.2.49
- The RPi must have it's SSH on, otherwise it cannot be accessed on a local network
- Both the computer you want to access the RPi from and the RPi must be on the same network, connected via ethernet
- On KiTTY select a SSH session
- Type the IP address of the RPi into the address bar
- Open Port