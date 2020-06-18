## Installation and Usage
- Download, unzip, and install KiTTY portable
- Open KiTTY, it should open the Configuration
- Select Serial on the Session tab
- Type the name of the port you would like to open
- Go to Serial under Connection
- Turn off Flow Control
- Open Port

This can be done for as many ports as desired, simply open KiTTY again and repeat the process.

*IMPORTANT NOTE: If KiTTY has opened a port and is accessing a port, it CANNOT be accessed by another program, as it is in use. If attempting to run a Python program that involves a port with KiTTY currently accessing it, the program will not run.