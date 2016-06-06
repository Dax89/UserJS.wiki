# UserJS.whenCreated()

### Arguments
1. **nodename:** The node's tag name do catch
2. **property:** The node's attribute to check
3. **valuergx:** The element's attribute value to observe, regex are supported too (optional, if ```undefined``` it catches all attributes)
4. **callback:** The user defined callback

### Description
Catch a created element with a specific tag and attribute.<br/>

### Example
```
// Catches all created <SCRIPT> elements with src attribute set that contains "google.com"
UserJS.whenCreated("SCRIPT", "src", "google.com", function(element) {
  console.log("Created: " + element.src);
});
```

### Return value
None