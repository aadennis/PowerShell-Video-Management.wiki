# Summary
This script converts AVI files to MP4, in order to save space (typically by a factor of 10 on larger files), at the cost of a very small reduction in quality.

It is a PowerShell wrapper over the [Handbrake CLI](https://handbrake.fr/rotation.php?file=HandBrakeCLI-1.0.7-win-x86_64.zip).
See my wordpress notes on this [here](https://dennisaa.wordpress.com/2017/06/11/powershell-avi-to-mp4-conversion-and-related/).

# Assumptions

My aim is that folks can make use of this without any knowledge of PowerShell, and the only prerequisites are:
* Basic knowledge of Windows, such as taskbars, the search icon, right-clicking (because this executes in PowerShell, let's forget .Net Core's other platforms )
* an ability to follow instructions (assuming _**I**_ can get those right)

# Instructions
## Setup Handbrake CLI
1. Create a folder [C:\Handbrake] on your Windows machine. (You could obviously use different folders, but for those who are not too techy, I figured an opinionated approach might help.)
1. Download the Handbrake CLI zip file (HandBrakeCLI-*.zip) from [here](https://handbrake.fr/downloads2.php), and save to any temporary location
1. Extract the content of the zip file  to any temporary location
1. The extraction will have revealed a file [HandBrakeCLI.exe]. Save that into the folder you created in the first step [C:\Handbrake]

## Setup the PowerShell script that will convert the files
1. From your Windows Search icon, type [PowerShell]: this will display [Windows PowerShell ISE]. Right click, and select [Pin to taskbar]
1. To download the PowerShell script that does the batch conversion, first click [here](https://raw.githubusercontent.com/aadennis/PowerShell-Video-Management/master/VideoManagement.ps1).
1. In that window, press ctrl-a to select all the text, and ctrl-c to copy all the text.
1. Create and edit a file [C:\Handbrake\VideoManagement.ps1], paste the content of the clipboard into the file, save, and exit.

## Converting your files
1. Create a folder [C:\VideoFiles], and put your AVI files inside that folder. _I have put 2 very short AVI files [here](https://github.com/aadennis/PowerShell-Video-Management/tree/master/SampleAviSet). You can test with those if you have no other AVI files handy._
1. Click on the PowerShell icon in the taskbar - this opens the PowerShell full-screen editor
1. Inside that editor, go to File/Open/[C:\Handbrake\VideoManagement.ps1]
1. Still inside the editor, from the icons along the top, click the larger of the 2 green play buttons 
1. The conversion has now started. After a few seconds, or a few minutes, depending on the size of your files, you will start to see a collection of .mp4 files appear in the folder [c:\VideoFiles], with the same name as the original avi, but with a .mp4 extension.
* Note that if a) it does not find any .avi files to convert, or b) the conversion has already been done, then it will just finish silently.

## Checking

If all has gone well, and if you have followed my locations, and used my test AVI files, that I would expect your folders to look like this after the conversion:

[[/images/mp4con02.JPG]]

[[/Images/mp4con01.JPG]]

, with the log file conversion*.log, looking something like this:

[[/images/mp4con03.JPG]]

showing speed and rate of conversion, and compression ratio. Note that on less trivial files, the ratio gets up to around 10.






















