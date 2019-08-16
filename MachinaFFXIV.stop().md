Starts the wrapper program. Use this and `start()` to enable and disable the program throughout your code.
# Usage
```
Machina.stop(callback);
```
`callback` is an optional function to be called once the wrapper starts.
### Example
```
Machina.stop(() => {
    console.log("Machina stopped!");
});
```