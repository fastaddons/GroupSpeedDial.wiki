## What is data collection consent?

Firefox [recently announced](https://blog.mozilla.org/addons/2025/10/23/data-collection-consent-changes-for-new-firefox-extensions/) new `data collection consent` warning popup, that add-ons needs to display, it they transmit sensitive information.  

This is great for the user privacy, because you'll know beforehand, which data can addon transmit out of your device!

However, the popup text is generic, and doesn't always match addon real behavior.  
This can cause confusion and a huge negative feedback from users and addon authors:  
https://discourse.mozilla.org/t/the-new-data-transmission-permissions-seem-to-be-misleading-to-users/149410

## Why `Group Speed Dial` needs `browsingActivity` permission?
My speed dial stores your URLs, and if you enable synchronization with my cloud server, your dials data will be transmitted out of your PC.  

This falls under the  `browsingActivity` section, see the table:  
https://extensionworkshop.com/documentation/develop/firefox-builtin-data-consent/

<img alt="image" src="https://github.com/user-attachments/assets/d03b09ed-25d4-49b5-abc6-160c2328ceb7" />

## Example prompt
<img alt="image" src="https://github.com/user-attachments/assets/a3e6bdc4-4306-4b3b-8fe7-8d7396da0352" />

## What does this mean for me as user
First of all - nothing is changing!  
This is just a formality to stay compliant with the new Firefox policy.  

Still applies that:  
- if you don't create cloud account, your dials data stays in your PC
- if you create cloud account and enable dials synchronization, your dials data will be transmitted to my server - but nobody else can access it (see [privacy policy](https://github.com/fastaddons/GroupSpeedDial/blob/master/PRIVACY_POLICY.md))
- if you enable [E2E encryption](https://github.com/fastaddons/GroupSpeedDial/wiki/Data-synchronization-with-End%E2%80%90to%E2%80%90End-encryption) your data will be encrypted before uploading to server, thus completely private!


## See also:
- 🚩 [Permission justification](https://github.com/fastaddons/GroupSpeedDial/blob/master/PERMISSION_JUSTIFICATION.md)
- 🔒 [Privacy policy](https://github.com/fastaddons/GroupSpeedDial/blob/master/PRIVACY_POLICY.md)
- 👨‍💻 [Author: Juraj Mäsiar (Slovakia)](https://www.patreon.com/fastaddons/about)