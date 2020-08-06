### Writing Data to a CSV File
- The data is retrieved from a serial port or instrument and assigned to variables within the program
- This is done with the split command, which breaks strings apart at intervals designated by characters of your choice
- The program takes the values of these variables and writes them to the csv file, in the order you decide

### Plotting Data
- Uses a simple command to read a list of data and plot it
- A number of different things can be altered when plotting, scale, intervals, and labels for example
- The program assigns the data to variables like x and y, and they are plotted
- Any type of numerical data can be plotted
- Data is read from a txt file or csv file
- There is a difficult discrepancy between the carriage return provided by txt files and by csv files, so I have yet to plot from csv files, but I will figure that out in the near future 
- The problem was with the extra lines of space at the bottom of the file
- Make sure that there is no extra space
- Both csv and txt files can be used, as long as there is no space at the bottom

### Plotting Data from Program
- So many constraints on the live data animation plotter
- You create a task or thread of sorts with the animation thread, called FuncAnimation
- Threads are made by saying def
- To add new data, the append command is used
- The program reads data and appends it to the x and y values, and the animation function displays it

### Interpolation
- Linear interpolation allows the graph of a data set to be extended between the points
- Conceptually, you take the slope of the line between two points, and draw a line through it, and then find the value at some point on this line
- This allows for approximations at values where data points are missing or not collected
- The equation for the value on an interpolation is as follows

yp = y0 + (((y1 - y0) / (x1 - x0)) * (xp - x0))

- Essentially y = mx + b
- This is a good way to find data from points in time when data was not collected, so in between intervals
### For Displaying Encoded Images to HTML
[Display Image in HTML Using JavaScript](https://bytenota.com/display-base64-image-in-html-using-javascript-and-jquery/)