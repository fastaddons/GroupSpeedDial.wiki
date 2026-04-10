## Basic checklist
1. **make sure Group Speed Dial is installed**
    - when you open New tab page, you should see your dials page
    - if it's not there, install it from: [Firefox Store](https://addons.mozilla.org/addon/groupspeeddial/), [Chrome Store](https://chromewebstore.google.com/detail/groupspeeddial/imfeikbeimbfpmgfkkmjekabdehiiajc) or [Edge Store](https://microsoftedge.microsoft.com/addons/detail/group-speed-dial/kojjikkbfcjakhlofbjbnlmibabmmcie)

2. **on the dials page, check the Cloud icon - it should show a check-mark and inside should be "synced" label:**
    - ![image](https://github.com/user-attachments/assets/ea59cd4d-0765-4988-adfd-3c3a1c8d186d)
    - if you see here "Login/create account", click it - it will open login page

3. **make sure you are logged to the same account on each device:**
    - open your cloud account page on each device: https://group-speed-dial.fastaddons.com/
    - do you see the same Name / Email?
    - ![account](https://github.com/user-attachments/assets/d7a2a738-0bd9-4f41-a993-f686c9d64b72)

4. **to synchronize also thumbnails, check Options page / Thumbnails**
    - ![Screenshot 2024-09-27 160114](https://github.com/user-attachments/assets/45b6a2be-91c0-4596-9ce0-9372a29d18d3)


## Synchronization errors
When you open your dials page, you may encounter a synchronization error message.

### Message: "There are already some dials in the cloud"
![image](https://github.com/user-attachments/assets/dee1b41b-05e3-4dc4-812c-349cd13c49ff)

1. This can happen, when you just installed Group Speed Dial on your new device, and you have logged into your existing account.  
In such case, click "Replace local" to download Cloud dials and replace your local (empty) dials.  
You can check state of your "Cloud dials" any time here:  
https://group-speed-dial.fastaddons.com/cloud/

2. If you however want to synchronize your current local dials to the cloud, and your old Cloud account has some old dials, use "Replace in cloud" button.  
This will upload your current local dials to the Cloud dials page.

In both cases, after clicking the replace button, your dials will continue to synchronize to/from the cloud with each change you make.  
And these changes are then synchronized between all your devices.

## Unexpected (old) dials page?
If you have (accidentally) created multiple accounts - for example using your existing Facebook and Google account, and you've login into the wrong (old) account, your current local dials will be automatically replaced by the dials from that account.  

### Undo last change
Recent changes to your dials can be always reverted from the main menu:  

<img width="312" height="524" alt="undo_bad_sync" src="https://github.com/user-attachments/assets/bb2d0b8e-685d-492d-aae0-7c44fee0e3f5" />

If you don't see the "Undo last change" in the menu, click the "History / backups" instead.  
It will open small window where you can see all recent changes.

NOTE: after you revert your dials to the previous state, these reverted dials will be automatically synchronized to the cloud account.


## See also:
- ✅ [Activating PRO features](https://github.com/fastaddons/GroupSpeedDial/wiki/Activating-PRO-version)
- ✉️ [Reporting bugs / contact support](https://github.com/fastaddons/GroupSpeedDial/wiki/How-to-report-issues-(contact-support))