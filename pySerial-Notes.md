## Basic Install and Setup 
- Follow configuration process on [https://www.youtube.com/watch?v=Pf-cGzOQmXU](https://www.youtube.com/watch?v=Pf-cGzOQmXU)
- Requires use of the Command Prompt
- Make sure that Python is accessible through the command prompt, follow instructions to add access
- Without access to Python and pySerial, `import serial` will not work in Python, and you will be unable to use the library
## Usage
- Begin Python program with `import serial`
- If this yields no errors, you have successfully setup pySerial
- Documentation can be found at this link [https://pythonhosted.org/pyserial/](https://pythonhosted.org/pyserial/)
- Basic commands include ser = serial.Serial("COM1"), write(), read(), and so on
## Special Notes
- In order to send text across serial ports, it must be converted to binary, this can be done by adding a b in front of the string. Ex. b"We did it boys!"
- When writing data to a serial port, it must be converted to binary, or else the number is treated as a float that defines how many bytes of data are transferred
- Basically, you need to transfer a binary string
- There is a finicky issue where b"..." converts the whole line to a binary string
- Instead of using b"..." to convert to bytes, .encode can be used to encode a string
- This results in the absence of the b before your text when it is interpreted
- Use .decode("utf-8") on the other side, this converts back to a string
- "utf-8" is a common encoding number, it is useful for converting to bytes and back from it
- ser.readline() can be used to read an entire line more efficiently, it is quicker and expends fewer resources looking for data
- readline() looks for "\r\n" to stop reading the line