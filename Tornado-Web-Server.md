### Notes and Useful Information
- Basic Tutorial: [https://www.toptal.com/tornado/simple-python-websocket-server](https://www.toptal.com/tornado/simple-python-websocket-server)
- Install Tornado on RPi with `pip3 install tornado` in the Command Prompt
- Helpful info for building a server on the RPi (Linux) [https://www.linux.org/threads/starting-with-tornado-in-python-setting-up-your-server.8637/](https://www.linux.org/threads/starting-with-tornado-in-python-setting-up-your-server.8637/)
- To find the address that the RPi is communicating to, open a command prompt and type `ifconfig`
- The inet: address + the port that the program is writing to is what to be put in a search bar to connect to the web server, plus a colon and the port number. Ex. 192.168.1.5:8888

### Plan for Non-blocking IO Tornado Web Server
Three Sensors Feeding Data --> Collected in 3 Queues --> Queues Feed to While Loop --> While Loop does Interpolation --> While Loop Feeds to Web Server --> Web Server Feeds Data to User

2Pac