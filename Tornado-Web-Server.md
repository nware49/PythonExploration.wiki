### Notes and Useful Information
- Basic Tutorial: [https://www.toptal.com/tornado/simple-python-websocket-server](https://www.toptal.com/tornado/simple-python-websocket-server)
- Install Tornado on RPi with `pip3 install tornado` in the Command Prompt
- Helpful info for building a server on the RPi (Linux) [https://www.linux.org/threads/starting-with-tornado-in-python-setting-up-your-server.8637/](https://www.linux.org/threads/starting-with-tornado-in-python-setting-up-your-server.8637/)
- To find the address that the RPi is communicating to, open a command prompt and type `ifconfig`
- The inet: address + the port that the program is writing to is what to be put in a search bar to connect to the web server, plus a colon and the port number. Ex. 192.168.1.5:8888

### Plan for Non-blocking IO Tornado Web Server
Three Sensors Feeding Data --> 

Collected in 3 Queues --> 

Queues Feed to While Loop --> 

While Loop does Interpolation --> 

While Loop Feeds to Web Server --> 

Web Server Feeds Data to User

This is some code I have been using for inspiration: [Raspberry Pi -> Web Server -> Arduino](http://niltoid.com/blog/raspberry-pi-arduino-tornado/#:~:text=Raspberry%20Pi%20%2B%20Arduino%20%2B%20Tornado%20Tornado%20is,it%20supports%20websockets%20and%20some%20other%20nice%20features.)

In theory, this is very similar to the project that I am working on, because the Arduino simulates the two sensors that are feeding data to the two serial ports of the Raspberry Pi. The power meter is treated similarly, because Linux interacts with USB ports in a similar fashion to how it deals with serial ports.

Program Outline: 

Note: Once the Web Server is Started, the Main can No Longer Be Interacted With
This is a result of the fact that the program must host the web socket, so an alternate thread must be spawned to host the web socket. The only way around spawning a new thread is to schedule callbacks, so that the program will go back and execute other things in between. 

Things that need to happen: 
- Ports and Sensors Initiated and Configured
- Web Server Configured
- Producer Threads Started
- While Loop Thread Spawned
- While Loop Needs to Feed to Web Server

Outline: 
Configure Sensors

Configure Web Server

Spawn Producer Threads

Spawn Web Server Thread

Start While Loop to Feed Data to Web Server

