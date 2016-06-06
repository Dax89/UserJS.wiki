# UserJS.path()

### Arguments
Variable

### Description
Join the contents of ```arguments``` array by using the '/' character in order to create an url for the current domain.

### Usage example
```
// Domain is www.foo.org
var s = UserJS.path("foo", "bar");

console.log(s);
// It will be printed www.foo.org/foo/bar
```

### Return value
Returns a string with the combined paths