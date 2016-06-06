# UserJS.capture()

### Arguments
1. **rgx:** The regex
2. **s:** The string
3. **callback:** The user defined callback with the captured group
4. **idx:** The capture index (optional, defaults is 1)

### Description
Captures a group in a regex

### Example
```
var s = "abc123abc";
UserJS.capture(/abc([0-9]+)abs/, s, function(c /*, captures */) {
  // It will be printed "123"
  console.log("Number is: " + c); 
});
```

### Return value
None