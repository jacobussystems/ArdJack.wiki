# ArdJackW

ArdJackW is another open-source application, but runs on a PC as a Windows console application.

The C++ source is in the `ArdJackW` folder, together with a Unit Test project.

Also developed in Visual Studio, ArdJackW uses most of the ArdJack code and user commands etc.


## Building ArdJackW

If you wish to use the supplied Visual Studio solution and project files, please note that you will need to modify at least the Include folder entries.  (You could also just start in VS from the source C++ files.)


## Devices

By default ArdJackW creates a Device called `win` (from class `WinDevice`), which has input Parts for disk memory space and current memory usage.

It also creates a Device called `vell0` for a Vellerman K8055D USB board.


