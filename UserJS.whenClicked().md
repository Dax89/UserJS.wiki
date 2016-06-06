# UserJS.whenClicked()

### Arguments
1. **selector:** The element type to be catched (uses [CSS Selectors](https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Getting_Started/Selectors))
2. **callback:** The user defined function
3. **autoremove:** If ```true``` the element is not observed anymore (optional, default is ```false```)

### Description
Catch a clicked element.<br/>
The callback has one argument (the clicked element) and it's possible to return ```true``` in order to disable the user defined callback.

### Example
```
UserJS.whenClicked("a[href]", function(element) {
  console.log("Clicked: " + element.href);
  return true; // Don't catch this event anymore
});
```

### Return value
None