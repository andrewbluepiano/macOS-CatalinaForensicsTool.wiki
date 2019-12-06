# System Report

#### Overview:
This function provides general configuration information for both the hardware and software of the system by generating a system profiler report. This is the equivalent of clicking the [Apple Logo in Menu Bar] -> About This Mac -> System Report…

#### Method Implementation:
Collects the most detailed level of information, outputs to a .spx file so that SystemInformation.app can display it in a nice and easily readable format.

#### AppleScript Method Name: 
systemProfile

#### Method Operation:
Runs command: system_profiler -detailLevel full -xml > SystemProfile.spx

#### Sample Output:
![System Report Sample Screenshot](https://i.imgur.com/Wvm760G.png)