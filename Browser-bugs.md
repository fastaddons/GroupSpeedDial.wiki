Some issues can't be fixed in the Group Speed Dial, because they originate in the underlying browser engine.  

Here you can see some notable issues. You can view them, **vote for them**, or even fix them (if you are a skilled programmer :)).

# Firefox issues
- [page thumbnails may miss some semi-transparent elements](https://bugzilla.mozilla.org/show_bug.cgi?id=1968201) - breaks screenshots
- [page thumbnails may not show some CSS effects, like "blur"](https://bugzilla.mozilla.org/show_bug.cgi?id=1657997) - breaks screenshots
- [Android homepage Shortcuts favicon is not fetched from extensions page](https://bugzilla.mozilla.org/show_bug.cgi?id=1964926) - bad homepage icon
- [Page content can move 1px after scrolling](https://bugzilla.mozilla.org/show_bug.cgi?id=1801098) - Live dial content shifts 1px after scrolling
- ["Undo Close Tab" and short-key "Ctrl + Shift + T" will now reopen hidden closed tabs! And make them visible.](https://bugzilla.mozilla.org/show_bug.cgi?id=1493431) - quite annoying!
- [cannot load file in the popup](https://bugzilla.mozilla.org/show_bug.cgi?id=1378527) - popup window cannot load any files
- [requesting permissions from popup window is not visible](https://bugzilla.mozilla.org/show_bug.cgi?id=1798454) - exporting backup first time won't work (bad UX)
- [Prevent closing Firefox when updating addon (which closes that addon tabs)](https://bugzilla.mozilla.org/show_bug.cgi?id=1904287) - can break addon
- [PBKDF2 with SHA-512 has poor performance compared to Chromium](https://bugzilla.mozilla.org/show_bug.cgi?id=1854562) - I can't use strong SHA-512 in Firefox
- [Scripting API can't inject into newly created tab (race condition)](https://bugzilla.mozilla.org/show_bug.cgi?id=1813585) - can randomly break certain features


# Chromium issues (Chrome / Edge / Brave / Vivaldi)
- [Feature request - extend "chrome.tabs.captureVisibleTab" API with `rect` parameter](https://issues.chromium.org/issues/423658618) - would allow less visible thumbnail generator
- [New tab page extension reported as not accessing the current page (new tab page)](https://issues.chromium.org/issues/40094705) - with the above bug would make thumbnails generator less annoying (almost invisible)
- [Implement "chrome.tabs.captureVisibleTab" for the Offscreen Document API](https://issues.chromium.org/issues/40251891) - would make thumbnails generator completely invisible
- [Calling "captureVisibleTab" fails on the "new tab" page if the extension overrides it](https://issues.chromium.org/issues/40068363) - same as above
- [scripting.executeScript can't inject into own extension pages](https://issues.chromium.org/issues/347506546) - would simplify my code
- [Create `chrome.offscreen.executeScript` API for easy DOM API access in the background script](https://issues.chromium.org/issues/382239118) - would simplify everyone's code :)

# Workarounds for some problems

## Firefox issue - disabling history breaks extension
If you change your Firefox settings to "Never remember history", it will make the internal IndexedDB database "read-only".  
Then when you perform almost any action, you will see an error message, saying something like:  
```
InvalidStateError: A mutation operation was attempted on a database that did not allow mutations.
```
### How to fix it:  
1. open `Firefox settings` / `Privacy and security` tab:  

    ```
    about:preferences#privacy
    ```
2. scroll down to the `History` section and enable "Remember history" option:  

    <img width="929" height="493" alt="image" src="https://github.com/user-attachments/assets/5b77670a-daec-4cc7-be06-2309a38b9891" />
