## Usage of pipes (`pipedInput`)
When defining a function, you'll see that the second of the required arguments (first one being [parameters](Parameters)) is `pipedInput`. What this is used for is redirecting the output of a previous command through a pipe (`|`) to the next one. The data that gets redirected is `stdout` (i.e what would otherwise would be printed to screen)
In the example of `echo Hello world! | tee hi.txt`, the command `tee` will be invoked as follows:
```python3
parameters[0] = "hi.txt"

pipedInput[0] = "Hello"
pipedInput[1] = "world!"
```
The reason being that `echo` `print`ed two "parameters" (in this case words, delimited by spaces) and those get sent to tee through `pipedInput`.
For that reason, your parameters and `pipedInput` can be handled separately (or ignored individually).