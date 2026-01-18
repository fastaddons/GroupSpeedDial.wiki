## 🚧 Article creation is in progress... 🚧

# Motivation for the E2EE (End-to-end encryption)
By encrypting data locally - before they are submitted to the server - your data are protected even on the server and on the way to server.  
This can help in the worst case scenarios - for example "man in the middle attack" or if the server gets hacked and all data are leaked.  

ℹ️ _Note that I'm doing my best to protect the server, it has automatic updates enabled and it's hosted at professional VPS provider Tilaa.com_

# Problems related to E2EE
One your data are encrypted, they can be decrypted only if you know the password, AND only if you are using Group Speed Dial of version 29.0 or newer.  

## Old versions of Group Speed Dial
Older versions doesn't know how to decrypt your data, so they will show you only the these dummy dials:  

<img width="613" height="271" alt="e2ee_dummy_data" src="https://github.com/user-attachments/assets/3d719d8b-f698-482c-b41e-d10f5201336c" />

### This can happen in these cases:  
- if you are visiting [Cloud Dials](https://github.com/fastaddons/GroupSpeedDial/wiki/Cloud-Dials-web-page) website - this is a temporary problem, I'm working on new version of Cloud Dials that will support E2EE and all other new features. It should be released in January/February 2026.

- if you are running Windows 7/8.1 and you are using Firefox ESR 115 - sadly, my addon no longer works on this version of Firefox. The minimum supported version is Firefox ESR 140. You will have to upgrade or change your operating system, or disable E2EE on the device where you were able to enable it.

## Forgetting your password
This can be a huge problem, so pay attention when setting up a new password.  

### The most common scenarios are:
- setting up a new computer - you will login to your [Cloud account](https://group-speed-dial.fastaddons.com/), but then you are presented with a password prompt on the dials page and you don't know the password.  
FIX: open one of your other devices / browsers, where the dials page shows your dials. Open the main menu / Master password / Change password.

## 🚧 Article creation is in progress... 🚧

# Implementation details

## See also:
- 🗂️ [Encryption details for shared dials/groups](https://github.com/fastaddons/GroupSpeedDial/wiki/Encryption-details)

