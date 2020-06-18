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