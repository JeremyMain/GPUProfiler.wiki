# Download and Extract
Download the GPUProfiler module (v1.07a or later) and extract to a local or shared drive. 
Ex. C:\Tool\GPUProfiler.exe

# Unsigned Executable Security Policy
The executable is not signed therefore launch GPUProfiler.exe and the following dialog box will be displayed:

![GPUProfiler First Launch Security Warning](https://imgur.com/A9m1BjK.png)

Uncheck the _"Always ask before opening this file"_

# Shortcut Creation
Next, right click on GPUProfiler.exe and select _"Create shortcut"_ and then right click the newly created shortcut and select _"Properties"_

In the _"Target:"_ field, add the following arguments after _"GPUProfiler.exe"_

`"-i 1 -d 480 -r 7 -f c:\data\%USERNAME%_%COMPUTERNAME% -t -m -x" `

![GPUProfiler Shortcut Properties](https://imgur.com/SR1XCPf.png)

**Flag options:**

`"-i 1", Sample interval = 1 second`

`"-d 480", Collection duration = 480 minutes`

`"-r 7", Repeat 7 times`

`"-f c:\data\%USERNAME%_%COMPUTERNAME%", Output file/path = c:\data\%USERNAME%_%COMPUTERNAME%`

`"-t", run from System-Tray`

`"-m", Start minimized`

`"-x", Exit after repeat count exhausted`

**NOTE:** The filename will be appended with the repeat count index and timestamp and the **".GPD"** extension.

# Run at Startup
To enable this shortcut to run at user logon, press `Win+R `to open the _"Run"_ dialog and enter `"shell:startup"` in the _"Open:"_ field.

![Run dialog](https://imgur.com/6Hl5Evd.png)


This will display the folder that contains the programs to run at startup/logon.
Copy the GPUProfiler shortcut to this folder. 
This shortcut will now run at each logon.

**NOTE:** From GPUProfiler v1.07a handling for logoff and shutdown events will trigger the application to save the in-flight data and stop data collection.