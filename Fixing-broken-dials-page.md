Did you opened your dials page and all you can see is blank page?  
Maybe with an error message in the corner?

## Before we start, make a backup!
Open Options page (through the main menu or toolbar icon), and export your dials data to a file:  
https://github.com/fastaddons/GroupSpeedDial/wiki/Backup-dials-data#-manually-by-exporting-your-dials-data-to-a-file  
*(even though the dials page is broken, the Options page should still work)*

## Why did it break?
The common source of problems is:
- **running out of free space** on your system drive - even for a moment - can break the browser storage
- **power outage / system crash** - can corrupt files
- **browser update** - may introduce new bugs (data migration scripts)
- **hard drive problems** - corrupts files
- **running PC cleaning / optimizing software** (e.g. old versions of CCleaner)

## How to fix it:
Browsers have auto-correction mechanisms, and often, all you need to do is restart your browser (or even better, restart PC).  

## What if restarting PC didn't helped
⚠️ **Before we proceed, make sure you have [exported a backup file](https://github.com/fastaddons/GroupSpeedDial/wiki/Backup-dials-data#-manually-by-exporting-your-dials-data-to-a-file)!** ⚠️  

Since most problems is caused by corrupted database files in the browser storage, the solution is to reinstall the extension.  
This is because uninstalling extension will delete all extension data, including corrupted files.  

⚠️ **Make sure to restart browser right after uninstalling Group Speed Dial!** ⚠️ Otherwise browser may not delete the corrupted files.  

After you install it back ([Firefox Store](https://addons.mozilla.org/addon/groupspeeddial/), [Chrome Store](https://chromewebstore.google.com/detail/groupspeeddial/imfeikbeimbfpmgfkkmjekabdehiiajc), [Edge Store](https://microsoftedge.microsoft.com/addons/detail/group-speed-dial/kojjikkbfcjakhlofbjbnlmibabmmcie)), it should be completely empty, so use your backup to restore your data.  
Or if you have a cloud account, click the cloud icon / Login, which will automatically download your cloud dials backup:  

<img width="255" height="205" alt="login_to_restore" src="https://github.com/user-attachments/assets/912f2745-dd67-421a-950e-0e270d9f38e2" />

### What if reinstalling didn't helped
If you reinstalled Group Speed Dial, but the dials page is still broken, it usually means your browser has a problem.  
#### If you are using Firefox, visit this storage test page:  
https://juraj-masiar.github.io/firefox-storage-test/  
*(the test takes only about 2 seconds and you should see "Storage is working." message)*  

If the storage test reports errors, it means your Firefox has broken storage engine.  
This can be fixed by using Firefox Reset:  
https://support.mozilla.org/kb/refresh-firefox-reset-add-ons-and-settings  

Resetting profile will preserve your passwords, bookmarks and other important data, BUT not add-ons data. So make sure to export your addons data if necessary.  
Before using Firefox Reset, I would suggest you to setup [Firefox Sync](https://www.mozilla.org/sco/firefox/sync/) - this will backup the list of installed add-ons and after the reset, it will reinstall them - then you can restore the data from the exported backup file.

### What if nothing helps!
Contact me to my support email (admin@fastaddons.com).  
Make sure to write what exactly happened, ideally include a screenshot, and if you see an error message, copy it into the email.  