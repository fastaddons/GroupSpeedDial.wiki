# Motivation for the E2EE (End-to-end encryption)
By encrypting your data locally - before they are submitted to the server - your data are protected even on the server and on the way to the server.  
This can help in some of the worst case scenarios - for example against "man in the middle attack" or if the server gets hacked.  

ℹ️ _Note that I'm doing my best to protect the server - it has automatic updates enabled, I'm the only one with access to it, and it's hosted at professional VPS provider Tilaa.com_.

# Problems related to E2EE
Once your data are encrypted, they can be decrypted only if you know the password, AND only if you are using Group Speed Dial of version 29.0 or newer.  

## Old versions of Group Speed Dial
Older versions doesn't know how to decrypt your data, so they will show you only the these two dummy dials:  

<img width="613" height="271" alt="e2ee_dummy_data" src="https://github.com/user-attachments/assets/3d719d8b-f698-482c-b41e-d10f5201336c" />

### This can happen if:  
- if you are visiting [Cloud Dials](https://github.com/fastaddons/GroupSpeedDial/wiki/Cloud-Dials-web-page) website - **this is a temporary problem**, I'm working on new version of Cloud Dials that will support E2EE and all other new features. It should be released in January/February 2026.

- if the Group Speed Dial 29.0 wasn't released yet for your browser - this is also a temporary problem, the new version should be approved for the Firefox and Chrome stores in the upcoming days

- if you are running Windows 7/8.1 and you are using Firefox ESR 115 - sadly, my addon no longer works on this version of Firefox. The minimum supported version is Firefox ESR 140. You will have to upgrade or change your operating system, or disable E2EE on the device where you were able to enable it.


## Forgetting your password
This can be a huge problem, so pay attention when setting up a new password and make sure to note the Recovery code:  
<img width="617" height="239" alt="recovery_code" src="https://github.com/user-attachments/assets/1e1721f9-9920-40aa-8c7b-059507ba5598" />
  

### The most common scenarios are:
- **setting up a secondary computer/browser** - after login to your [Cloud account](https://group-speed-dial.fastaddons.com/), you are presented with a password prompt on the dials page and you don't know the password.  
**FIX 1:** open one of your other devices / browsers, where the dials page shows your dials. Open the main menu / Master password / Change password, and change your password.  
**FIX 2:** if your browser didn't auto-fill your old password in the "Change password" window, go to the main menu / Master password / Unlock - and here click the "Forgot password" in the right corner and after 60s you will be able to click "Remove password". Note that removing your password will disable dials synchronization, so you'll have to re-enable it in Options page / Synchronization tab.  
**After applying these fixes, you'll have to restart the new browser that you've been setting up.**

- **setting up new computer after loosing access to the old one** - if you don't have any other device with your dials unlocked, and your Cloud dials are encrypted, and you don't remember your password, and you don't have your "Recovery code", your data are likely forever gone.  


# Implementation details
If you are interested in how the encryption works under the hood, read this article:  
- 🗂️ [Encryption details for shared dials/groups and E2EE](https://github.com/fastaddons/GroupSpeedDial/wiki/Encryption-details)

