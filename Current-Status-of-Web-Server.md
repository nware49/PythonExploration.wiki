# Capabilities
Program Name: ThreadedWebServer.py HTML File: WebsiteLayout.html

The correct files can be found in the directory /pi/home/Tornado/
- Collects data from Transmissometer, CTD, and Power Meter
- Logs Data in CSV Files on Raspberry Pi
- File names start with the day on which they were collected
- Data is appended to each file, so if a file with the current date does not exist, it is created and data is logged, but if a file does exist, the program does not overwrite the data, it creates a new heading and appends data below
- The files currently have to be in the same directory as the program that is running. This could eventually be changed so that the program creates a folder and puts the files there instead to improve organization.
- The files are as follows: XMissData, CTDData, PMData (Raw Data Files) and CTDInterp, PMInterp (Files with data from CTD and PM Interpolated to XMiss timeline)
- These files can be tracked live with an ethernet connection to the RPi through a terminal using join command? Maybe? I don't remember command name.
- Pi IP Address: 192.168.2.49
- Pi Logins:   username: pi   password: Shortstop49 (These can be used to connect to the Pi through a terminal)
### Running the System
- Connect the 13 Pin Out to the Ethernet/Power Switch Connector that we made
- Close the connection between the Battery Power clips to complete the short. This will turn on the batteries.
- Close the connection between the System Power clips to complete the short. This will give power to the Raspberry Pi and any connected sensors.
- To run the program, you'll need to connect the ethernet cord to a computer or an ethernet switch. Then open a terminal.
- To open the terminal, open kitty_portable.exe and select SSH. The address that you want to connect to is that of the Raspberry Pi, 192.168.2.49
- Open the session, and you're going to want to find the program in the Tornado folder. I would suggest typing ls -l to look for the folder.
- Once you are in the correct directory, you can run the program with the command python3 ThreadedWebServer.py
- Running the program will initiate the sensors, and you can now access the Website.
- To get to the website, type 192.168.2.49:8888 into a web browser. When it loads, data should flow to the website.
## Web Server Capability
- After running the program "ThreadedWebServer.py" a web server can be accessed by opening 192.168.2.49:8888 on any web browser. 
- Important: The device must be connected via ethernet to the Raspberry Pi
- If an ethernet connection cannot be established, try restarting the Pi
- As long as the program is running, you may access or close the web sessions with the program, and if you reload the page, the program will restart your session. 
- Because the program operates a non-blocking IO WebSocket, there is no limit on the number of sessions that can be open at once.
- The numbers displayed on the screen are no more than approximately 1 second behind live, as the only delay occurs while waiting for all sensors to provide a most recent data point.
- The Web Server and program in general will run with any combination of sensors. Data will be fed to the web server, regardless of whether it is interpolated or not. If it is not interpolated, the samples will be no more than a second apart.
## Limitations
- There are a few things that cannot be done when running the program. 
- This does not mean that the program will be terminated, it just means that data may not be accurate or even received at all.
- The power meter can be unplugged during operation, however if you plug it back in, it will not resume feeding data, because it's initialization sequence happens only once at the beginning of the program.
- The CTD can also be unplugged during operation, however if you plug it back in, it also will not resume feeding data, because it's initialization sequence happens only once at the beginning of the program.
- If you unplug the transmissometer, the other two sensors will not be interpolated to the same time base, because the transmissometer data stream provides this timeline.
