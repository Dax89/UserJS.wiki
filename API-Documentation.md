# API Documentation
APIs are contained in UserJS file.<br/>
<br/>
They are implemented as plain Javascript code (no jQuery) in order to keep dependencies at minimum (currently the core library is standalone), and they are just a thin wrapper around WebAPIs.<br/>
<br/>
UserJS is attached in **window** object and it's an instance of UserJSObject, so it's available globally.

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
|  undefined  | **redirect** | A simplified version of window.location.href |
|   string    | **path** | Makes an URL using the current domain |
|  undefined  | **capture** | Captures a group in a regular expression (if any) |
|  undefined  | **inject** | This is the main function |
|  undefined  | **injectCSS** | Insert an user defined CSS in the current page |
|  undefined  | **whenClicked** | Executes an user defined callbac when a specific element is clicked |
|  undefined  | **whenCreated** | Executes an user defined callbac when a specific element is created |
|  undefined  | **query** | "Callback supported" version of document.querySelector() |
|  undefined  | **disableListeners** | Disable specific event listeners |
|  undefined  | **clearListeners** | Remove event listeners from a specific element |
|  undefined  | **addClass** | Adds a CSS class in a specific element |
|  undefined  | **removeClass** | Removes a CSS class in a specific element |
|  undefined  | **replaceClass** | Replace a CSS class in a specific element |
|  undefined  | **overrideStyle** | Overrides the "style" attribute in a specific element |
|  undefined  | **whenReady** | Executes an user defined callback after the page is loaded |
|  undefined  | **hide** | Hides a specific element |
|  undefined  | **show** | Shows a specific element |
|  undefined  | **removeElement** | Removes a specific element |
|  undefined  | **appendElement** | Inserts a new element |
|    bool     | **isElement** | Compares an element with a CSS Selector |
|  undefined  | **get** | Simple, callback supported version of XMLHttpRequest (GET Version) |
|  undefined  | **post** | Simple, callback supported version of XMLHttpRequest (POST Version) |
|  undefined  | **jsonp** | Executes a JSONP request, reply is sent to an user defined callback |