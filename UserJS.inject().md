# UserJS.inject()

### Arguments
1. **domain:** The domain(s) where the user defined function needs to be executed
2. **callback:** The user defined function
3. **waitload:** Executes the callback after the page is loaded (optional, default is ```false```)
4. **interval:** Wait ```interval``` mseconds after the page is loaded (optional)
5. **repeat**: Repeat ```interval``` mseconds (optional, default is ```false```)

### Description
This is the entry point function.<br/>
<br/>
If a function needs to be executed for more domains it's possible to combined it by using ```"domain1|domain2|domain3"``` string, string-regex are supported too.<br/>
The callback doesn't return anything and has no arguments.

### Return value
None