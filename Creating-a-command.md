As mentioned in the [Readme](https://github.com/c4rlosga/mosh/blob/master/README.md),

Open `commands.py` and create a function (**above** line 84, where `__comands = {` is) with your desired name and **two** (required) parameters (typically named `Parameters` and `pipedInput`).
  For this example, we'll use helloWorld:
  ```python
  def helloWorld(Parameters=None, pipedInput=None):
    print("Hello world!")
    pass
  ```
Now, you need to edit `__commands` in the same file and add a line with the command (as in what will the user type) and the name of the function you've just written.
  In this case, we'd add this:
  ```python
  __commands = {
  [...]
  'hello'  : helloWorld
  [...]
  }
  ```
After saving that, you can type `reload` if you have a running instance or open a new instance of `mosh` to use `hello`, your new command!
  Further information can be found in the [project Wiki](wiki/Home)

#### **NOTE:** The command name (`hello` in the example) **CANNOT** have spaces. It can use underscores or dashes but not spaces.

Once you've defined your function, you can now summon other Python modules, code or files to your heart's content. The only requirement is that you return the flow of execution back to mosh by `pass`ing or `return`ing. If you raise any unhandled exception, mosh will attempt to catch it in order to continue execution.

Another note on the topic of execution is that anything `print()`ed on screen will be treated as [piped input](wiki/Piped-input), should the command be piped to another one.
(e.g. `your_command | tee command.log` would make all of `your_command`'s output get piped to `tee`)