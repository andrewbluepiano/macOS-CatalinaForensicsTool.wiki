# Unified Logs

#### Overview:
Starting with macOS 10.12, the main format of logging used by the system is the unified log. Unified logs provide information on the log data in both memory and on the disk.

#### Method Implementation:
Runs a shell command to get the entirety of the unified log, outputs to a .logarchive file viewable by Console.app

#### AppleScript Method Name:
getUnifLogs

#### Method Operation:
Runs command: sudo log collect --output unifLogs.logarchive

#### Information Gathered in this Report:
The entirety of the unified log from when it was implemented in 2016

#### Sample Output:
![Unified Logs Sample Output](https://i.imgur.com/xXVY8ld.jpg)

