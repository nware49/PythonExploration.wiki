## Using Nate-O-Meter
### Setting the Date and Collecting Data
- Insert the "System Enable" Plug to Nate-o-Meter
- Plug in ethernet to an ethernet switch
- Once a connection has been established, open a Kitty or Putty terminal
- Use 192.168.2.49 as the IP Address to open a SSH connection
- Enter the username and password

Username: pi

Password: Shortstop49

- Use this command sequence

date 060902002021 *(Date is in format month, day, time, year)*

sudo reboot

- This will get the Nate-o-Meter on the correct time base so that the files will not be overwritten
- To view the files, use the command:
cd Tornado
ls -l
- The files that corresponds to the date you entered will contain the data
- The file that ends with "AllDataFile.csv" will contain all data points

## Accessing the Web Server
- Use Firefox or Google and go to 192.168.2.49:8888
- This will allow you to access the web server so that you can see live data

## Charging Batteries
- Insert the "Battery Charge Enable" Plug
- Charge at 16V, it should charge at 0.65A
