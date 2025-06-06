_Available in version 28.0 (currently being released to Firefox/Chrome stores)_

## Motivation
Do you also hate it - clicking the "Login" button every time you visit some page?  
Or scroll the page every time you want to see the daily lunch menu?  
These mundane tasks are draining your energy and **Actions** feature is here to help!  

## Conditions / Actions / Await
### Actions are grouped into 3 categories:
![actions_categories](https://github.com/user-attachments/assets/d56303b9-b5f1-4bed-8301-ecd68e5169c2)

## Conditions
Conditions can be used to restrict action execution:  
- **URL is** - the URL in the address bar must match perfectly
- **URL contains** - the URL must contain the specified text
- **Title is** - the page title must match perfectly
- **Title contains** - the page title must contain specified text

For example, if you want to run the actions only when the page redirects you to the login page, you can use "URL contains" condition:  

![url_contains](https://github.com/user-attachments/assets/0cdb6b8e-c78c-4e78-a8af-6599d0bf0a4c)

## Actions
- **Click** - performs "Click" on the specified element on the page (button, link, image, etc...)
  - you can specify what element to click using CSS or XPATH selector
- **Scroll** - scroll the page by a specified number of pixels

For example, if you want to click a button with a text "Login", use the following "Click" action:  

![Screenshot 2025-06-06 at 11-03-35 Home group](https://github.com/user-attachments/assets/fea8c930-e260-455d-9ec6-960409216c29)

Here we are using `XPATH` selector:  
`//button[.//text()[normalize-space()='Login']]`

Similarly, if you want to click a link with a specific text, use this `XPATH` selector:  
`//a[.//text()[normalize-space()='Login']]`

You can find more examples at the end of this article.

## Await
# 🚧 coming soon!

## Troubleshooting
# 🚧 coming soon!

## Security
Due to security reasons, some actions on pages are purposely limited.  

### Limitations:
- only a single **Click action** is allowed
- no data input actions
- actions are executed only when you Left click a dial and the page loads in current tab
- actions are executed only after the page is fully loaded

There is a plan to allow more actions, but it will require manually enabling them per dial, per device, after each change.

## Examples:
# 🚧 coming soon!