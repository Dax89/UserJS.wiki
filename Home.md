# UserJS API Documentation
APIs are contained in UserJS file.<br/>
<br/>
They are implemented as plain Javascript code (no jQuery) in order to keep dependencies at minimum (currently the core library is standalone), and they are just a thin wrapper around WebAPIs.<br/>
<br/>
UserJS is attached as a property in [window object](https://developer.mozilla.org/en-US/docs/Web/API/Window) and it's an instance of ```UserJSObject```, so it's available globally.

# API Reference
Most of the UserJS methods supports uses callbacks in order to avoid duplicate if statements and reduce the code size.<br/>
<br/>
_(Every method is clickable in order to get argument and extended informations)_

### Properties
|    Type     |  Name  |              Description              |
|:-----------:|:------:|:-------------------------------------:|
|    string   | domain | Shorthand of window.location.hostname |
| HTMLElement |  html  | Contains he &lt;html&gt; element      |

### Methods
| Return Type |     Name     |                         Description                      |
|:-----------:|:------------:|:--------------------------------------------------------:|
|  undefined  | [redirect](https://github.com/Dax89/UserJS/wiki/UserJS.redirect()) | A simplified version of window.location.href |
|   string    | [path](https://github.com/Dax89/UserJS/wiki/UserJS.path()) | Makes an URL using the current domain |
|  undefined  | [capture](https://github.com/Dax89/UserJS/wiki/UserJS.capture()) | Captures a group in a regular expression (if any) |
|  undefined  | [inject](https://github.com/Dax89/UserJS/wiki/UserJS.inject()) | This is the main function |
|  undefined  | [injectCSS](https://github.com/Dax89/UserJS/wiki/UserJS.injectCSS()) | Insert an user defined CSS in the current page |
|  undefined  | [whenClicked](https://github.com/Dax89/UserJS/wiki/UserJS.whenClicked()) | Catches a clicked element |
|  undefined  | [whenCreated](https://github.com/Dax89/UserJS/wiki/UserJS.whenCreated()) | Catches a created element |
|  undefined  | [query](https://github.com/Dax89/UserJS/wiki/UserJS.query()) | Simple version of document.querySelector() |
|  undefined  | [disableListeners](https://github.com/Dax89/UserJS/wiki/UserJS.disableListeners()) | Disable specific event listeners |
|  undefined  | [clearListeners](https://github.com/Dax89/UserJS/wiki/UserJS.clearListeners()) | Remove event listeners from a specific element |
|  undefined  | [addClass](https://github.com/Dax89/UserJS/wiki/UserJS.addClass()) | Adds a CSS class in a specific element |
|  undefined  | [removeClass](https://github.com/Dax89/UserJS/wiki/UserJS.removeClass()) | Removes a CSS class in a specific element |
|  undefined  | [replaceClass](https://github.com/Dax89/UserJS/wiki/UserJS.replaceClass()) | Replace a CSS class in a specific element |
|  undefined  | [overrideStyle](https://github.com/Dax89/UserJS/wiki/UserJS.overrideStyle()) | Overrides the "style" attribute in a specific element |
|  undefined  | **whenReady** | Executes a callback after the page is loaded |
|  undefined  | **hide** | Hides a specific element |
|  undefined  | **show** | Shows a specific element |
|  undefined  | **removeElement** | Removes a specific element |
|  undefined  | **appendElement** | Inserts a new element |
|    bool     | **isElement** | Compares an element with a CSS Selector |
|  undefined  | **get** | Simple version of XMLHttpRequest (GET Version) |
|  undefined  | **post** | Simple version of XMLHttpRequest (POST Version) |
|  undefined  | **jsonp** | Executes a JSONP request |