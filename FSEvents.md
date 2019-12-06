# FSEvents

#### Overview:
FSEvents is an API in macOS that monitors and records all changes to the filesystem. The information is written to a FSEvents database file named .fseventsd that is stored at the root of the drive it contains logs from. This helps with understanding records that have been written to a specific volume in memory. There is potential for a user to be able to disable the FSEvents api in theory, but it is extremely unlikely, as in addition to most users being unaware of the service, it would be disruptive to the operation of macOS and its recovery operations.

#### Method Implementation:
The implementation of this function is unique in a few ways.
- As there is no native way on macOS to parse this database as a user, the program relies on using David Cowen's FSEventsParser application to parse the .fseventsd database to a sqlite database, and tsv file.
- This requires including a unix executable static binary in the Cocoa application, then calling it using the shell, from AppleScript.
- That means that this function offers an example for others who fork the application that they can use to take their existing binaries used for forensics, and implement them easily into the GUI.

#### AppleScript Method Name: 
fsEventsParse

#### Method Operation:
Runs Command: sudo ./FSEParser_V4 -s /.fseventsd/ -o /outputfolder -t folder

#### Dependencies: 
David Cowen's FSEventsParser: https://github.com/dlcowen/FSEventsParser

#### Sample Output
![FSEvents Sample Output](https://i.imgur.com/JuI1YJ9.jpg)