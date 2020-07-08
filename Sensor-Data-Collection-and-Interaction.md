### Notes and Debugging
- The transmissometer seems to be sending b'\xec?e\n'
- "utf-8" standard decode cannot decode this message
- This was a result of the incorrect setting of the baudrate
- The baudrate defaults to 9600, and the transmissometer works at 19200
- The faulty baudrate was causing the data to be interpreted weirdly, and so now that the correct baudrate is used, the data is correctly decoded
- Transmissometer is sending data every 0.8 seconds approximately
- CTD is sending data every 1.5 - 1.6 seconds
- Actually getting a very bad interpolation
- Could be a result of using the wrong variables
- Could be writing the wrong data points
- During the code conversion, the variables may have gotten mixed up

### Interpolation Problem Diagnosis
- The issue is that the CTD provides data at a much slower rate than the transmissometer
- The transmissometer can provide as many as three data samples for every CTD data point
- The program does not use the most recent data point, and instead will only interpolate once for every CTD data point that is received
- I am using a list or a one dimensional array, the program calls it a collection or deque
- If I had a two dimensional array, I could assign the values to this array and then refer to it
- I was originally under the impression that if the two sensors could offer data at the same times, they would never be out of sync, and the times would never get out of alignment

### Starting the CTD in Python
- CTD is started with the startnow\r command
- This can be send across the serial port to start the CTD
- Fairly simple, however if the CTD is already running, it may throw an error
- So, the code checks to see what the CTD is putting out, and if it needs to be started, the prompt is sent