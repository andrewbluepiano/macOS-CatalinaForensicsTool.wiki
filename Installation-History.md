# Installation History

#### Overview:
Backs up /Library/Receipts/InstallHistory.plist, which is a log of all2 software & update installations to the system.

#### Method Implementation:
When making copies of information for forensic analysis on macOS using the ‘cp’ command, you must use the -p flag to preserve the metadata of the file.

##### Known Flaw in Functionality:
This file in rare cases can be missing an installation or two. It needs to be supplemented with the result of running another command. Writing this without my notes right now, but I believe its some version of pkgutil.

#### AppleScript Method Name: 
getInstallHist

#### Method Operation:
Runs command: cp -p /Library/Receipts/InstallHistory.plist /OutputLocation

#### Relevant Information Contained:
Installation date, name displayed to user during installation, package identifier strings, name of process that called the installation.

#### Sample Output:
![Install History Sample Output](https://i.imgur.com/YPNz6uj.jpg)