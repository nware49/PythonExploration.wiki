### Successfully Created a Pair of Programs that can Send, Write, Receive, Read, and Print Data over Serial Ports
- Edgeport used for trial
- Utilizes two programs, PySerialWriteSend.py and PySerialReadPortRecieve.py
- Programs are equipped with light Exception Handling, such that if the desired port is unavailable, an error message is sent to the user stating that the port is in use or does not exist
- This allows users to make sure that there are no other existing programs open that may be using the desired serial port
- Needed to run receiving program first
- Receiving program runs forever, looks for updates, or incoming data to the port
- Run the sending program, and the sent data will be printed on the screen of the receiving program
- Added a Keyboard Interrupt feature, where Ctrl - C can be pressed, and the program will break out of the while loop and quit running. This feature was added to both programs.
- 