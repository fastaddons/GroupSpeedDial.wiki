**Google is pushing a new extensions format called "Manifest V3" which removes some capabilities from extensions.**  
All Chrome extensions must be migrated before [January 2023](https://developer.chrome.com/docs/extensions/mv3/mv2-sunset/).  
Firefox will support current V2 extensions for longer (no deadline is set yet).


### Which features won't work in Chrome in 2023:
- **Crop / Scale** - most pages won't load in "iframe" due to CSP headers which can't be removed in V3. There is no good workaround yet.

_(this list is updated as I work on the migration)_

This will affect all Chromium browsers - Edge, Vivaldi, Brave, Opera.  
Firefox will not be affected at first, but eventually it will stop working as well. Also I'm not sure how hard it will be to keep this extension compatible with V2 once Firefox adds support for V3.