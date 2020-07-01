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