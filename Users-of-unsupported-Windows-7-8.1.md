## The root cause of the issue
If you are running Windows 7 or 8.1, you can only install old versions of browsers:
- Firefox 115
- Chrome 109
- Edge 109

These are now many years old (released in summer 2023), and they are missing a lot of new features - not just for you, but for the web-developers / addons.  
This means, that even normal webpages will sooner or later stop working correctly in them.  

And don't forget the **security vulnerabilities**! Especially when using Chrome/Edge 109 - these are full of holes and malware can enter your PC if a page contains a single bad image ([CVE-2023-4863](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2023-4863)), for example displayed by an advertisement provider on a reputable page!

## Group Speed Dial support
I'm always trying to keep support with the "still supported" browser versions, these days it's:
- [Firefox ESR 153](https://www.firefox.com/en-US/download/all/desktop-esr/win64/en-US/)
- Chrome/Edge ~140

## Installation of legacy Group Speed Dial 26.0
If you are using **Firefox ESR 115**, then you can install only old `Group Speed Dial version 26.0`:
1. download the [groupspeeddial-26.0.xpi](https://github.com/fastaddons/GroupSpeedDial/raw/refs/heads/master/dist/groupspeeddial-26.0.xpi) file
2. once downloaded, drag the file and drop it onto the Firefox window
3. installation prompt will be shown


## TIP: Windows 11 works on old PC too!
Microsoft doesn't want you to know, that you can install Windows 11 on old hardware without TPM / modern CPU / Microsoft Account!  

For example, using popular [Rufus](https://rufus.ie/) tool, you can create Windows 11 installation USB flash drive, that can be used to upgrade any PC.  
For more info, ask you AI chatbot, or see one of many tutorial articles:  
https://www.tomshardware.com/how-to/bypass-windows-11-tpm-requirement