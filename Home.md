Welcome to the Facebook_Timer wiki!

##  Getting Started
Google Chrome extensions are very easy and develop and follows a smooth development structure. At first, it might be difficult to understand what is being done. If this is the case, just give a reading to the end of page and all your doubts might be cleared (or atleast you will get a way to clear the doubts).
The various files in Facebook_Timer extension are:-

*  **manifest.json**  
manifest is nothing more than a metadata file in JSON format that contains properties like extension's name,  description, version number and so on. At a high level, it is used to declare to Chrome what the extension is going to do, and what permissions it requires in order to do those things. 

> All the files written inside _content_scripts_ of `manifest.json` file are injected on facebook's page and will be referred to as content-script from now.

* **icon.png**  
This is an image file which shows as action icon of the extension.

* **timer.js**  
This is the main content-script of this extension. This JavaScript file is injected in facebook's page by the extension. Tasks like displaying timer on facebook's page and updating + storing timer values is done by this script.  
`Dependencies: functions.js`

* **functions.js**  
Various timer functions and functions for storing and retriving timer using `Chrome Storage API` is implemented in this JavaScript file. This file is injected on facebook's page before our content-script `timer.js` file. See the manifest.json file -> functions.js is written before timer.js.

* **popup.js**  
This JavaScript file is not used as a content-script. This is included in the `popup` page of extension. popup page shows up on clicking the action key of extension.  
`Dependencies: functions.js`

* **popup.html**  
This is our popup page and shows up on clicking the action icon of the extension. It shows up _Total Usage_ and _Current Usage_ of facebook and have 2 buttons - _Refresh_ and _Reset Current Timer_. 

* **style.css**  
This is the stylesheet file which contains css properties aka styling of popup page and timer that is shown of facebook's page. 

