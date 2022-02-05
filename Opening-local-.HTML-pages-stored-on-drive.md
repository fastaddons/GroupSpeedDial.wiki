By default, browses won't allow you to click on a link (dials are links!) which points to a locally stored ".html" file.  

## Solution for Chrome / Edge / Chromium based browser: ##
1. open "**chrome://extensions**" page
1. find "**Group Speed Dial**" and click "**Details**"
1. enable "**Allow access to file URLs**"

![Screenshot 2021-03-19 14 08 06](https://raw.githubusercontent.com/fastaddons/GroupSpeedDial/master/resources/local_html/chrome_enable_local_html.png)

## Solution for Firefox: ##
1. open "**about:debugging#/runtime/this-firefox**" page and find "**Group Speed Dial**" and copy "**Internal UUID**"
1. open "**about:config**" page and create these 3 entries - all of them are type "**String**".
```
name:  "capability.policy.policynames"
value: "localfilelinks"

name:  "capability.policy.localfilelinks.checkloaduri.enabled"
value: "allAccess"

name:  "capability.policy.localfilelinks.sites"
value: "moz-extension://<Internal UUID copied in the first step>"
```
It should look like this (except for the UUID which will differ on each device):

![Screenshot 2021-03-19 14 08 06](https://user-images.githubusercontent.com/55486931/111785499-f9bbdd80-88bc-11eb-967f-98a03d2277f4.png)

## General solution for any web-browser - locally running HTTP server: ##
The solutions above should work just fine, but often is it's recommended to use a local web-server instead.  
However configuring a local web-server can be complicated for normal users.  
Popular lightweight web servers are "NginX" and "Apache HTTP Server".

### Resources: ###
This article was written using these resources:
- https://wiki.mozilla.org/WebExtensions/Filesystem
- https://superuser.com/questions/1513156/how-do-i-instruct-firefox-to-allow-me-to-open-file-urls-on-a-localhost-serve
- http://kb.mozillazine.org/Firefox_:_Issues_:_Links_to_Local_Pages_Don%27t_Work
- https://discourse.mozilla.org/t/opening-links-to-local-files-file/16449
- https://github.com/fastaddons/GroupSpeedDial/issues/36#issuecomment-788283828


