## Customization of the prompt
Currently located at [mosh.py:17](https://github.com/c4rlosga/mosh/blob/master/mosh.py#L17), it's set to display the current working directory name, though it can be customized with other information that will be updated after each command (or when redrawn to screen).
There's currently no way to update it in a "live" fashion to display, for instance, the current time.

The lambda will evaluate the f-string inside, running any functions or calls inside, as long as they return a string that can be concatenated.
Any functions used inside the f-string must be defined above the `class Shell:` definition (basically, define functions before the f-string itself)