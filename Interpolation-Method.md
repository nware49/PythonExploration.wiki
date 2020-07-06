### Logistics of the Linear Interpolation
Here I will explain how the interpolation code I used actually gets, manipulates, and interpolates the data.
- This is the math used yp = y0 + (((y1 - y0) / (x1 - x0)) * (xp - x0))
- yp is the value of y that is solved for
- Data is read from the thread queues, and appended to a list, in the proper format, so that they can be fed into the equation late
- The data gets time stamped with `time.time()` when it is read from the queue, and this floating point time is used for calculations
- Later, this floating point is converted back into a readable time and date using `time.ctime()`
- The values are fed into this equation from the lists, and the math is worked out to find the value at the interpolated point
- Values are pulled from the list, which is constantly updated with the new values, however it is important to note that the interpolation will always be two points behind
- The math pulls values from 2 points in the past, because this ensures that there will always be a point on either side of the master time point
- The first set of data is treated as the master time line, and it is what determines where the values are interpolated at
- When interpolating, the code is creating a data point that coincides with the time at which the master data point was collected, so that the values are meaningful in the sense that they came from the same point in time, and thus they better represent the conditions present at this moment
- Difficulties arise when one data sensor is behind or cuts out, and so by interpolating data that is slightly in the past, we avoid the missing data component, because there will most definitely be data to interpolate between
- The interpolation process can be repeated for additional sensors or data sets, so that data points can be acquired from precise moments in time for all sensors, even if they did not provide data at that instant
### Potential Cases and Handling While Loop
- There are a number of different circumstances that could be present when receiving data, so the code must be able to handle any one of them.
- First off, if the program is running before there is data getting sent, it will be unable to get any data to plot, so both queues will be empty, and thus the program will sleep 0.1 seconds, and try to get data again
- If either of the queues are empty, the data could have been collected at an intermediate point in time, if the sensors are collecting at different rates, and so by sleeping 0.55 seconds, half of 1.1 seconds, the sending rate of the slower sensor, we can almost ensure that a full data set will be collected, unless there is a disconnection between the receiver and the sensor
- After waiting, if both queues are then full, the program then goes through the process of interpolation, and then the data is plotted to all columns of the csv file, and the interpolation validity is given the value "True"
- Alternatively, after waiting, if one of the queues is still empty, the sensor must have disconnected because data is not getting provided
- So, the program then proceeds to collect data from the one queue that is still getting data, and this data is written to the csv, with x's in the boxes that are not able to be filled. 
- If either of the queues are empty, an interpolation cannot be performed, and thus the interpolation validity is given the value of "False"