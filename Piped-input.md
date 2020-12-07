## Usage of pipes (`pipedInput`)
When defining a function, you'll see that the second of the required arguments (first one being [parameters](Parameters)) is `pipedInput`. What this is used for is redirecting the output of a previous command through a pipe (`|`) to the next one. The data that gets redirected is `stdout` (i.e what would otherwise would be printed to screen) as a string.
In the example of `echo Hello world! | tee hi.txt world.txt`, the command `tee` will be invoked as follows:
```python3
parameters[0] = "hi.txt"
parameters[1] = "world.txt"

pipedInput = "Hello world!"
```
The reason being that `echo` `print`ed and that output got sent to tee through `pipedInput` as a single string.
For that reason, your parameters and `pipedInput` can be handled separately (or ignored individually).