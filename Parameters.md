## Use of `parameters` in a function
When defining a function (typically external, in `commands.py`) you'll see that one of the two required arguments is `parameters` along with [pipedInput](wiki/pipedInput).
What it contains is a list (Python term for array) with the arguments that the user passed for that command.

For instance, if the user runs:
`cat file1.txt file2.md file3.cpp`
then parameters would be as follows:
```python
parameters[0] = "file1.txt"
parameters[1] = "file2.md"
parameters[2] = "file3.cpp"
```
&nbsp;

And, in the case of chained/piped commands, it'll only contain the parameters for itself.
In the example `echo Hello world! | tee hi.txt`, the command `echo` will have these parameters:
```python
parameters[0] = "Hello"
parameters[1] = "world!"
```
whereas `echo` will have one parameter:
```python
parameters[0] = "hi.txt"
```