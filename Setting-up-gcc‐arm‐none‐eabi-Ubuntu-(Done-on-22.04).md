Getting `gcc-arm-none-eabi` from apt does not work on newer Ubuntu versions. Therefore here is a quick guide on how to install it.
1. For setting up gcc-arm-none-eabi follow this [tutorial](https://askubuntu.com/questions/1243252/how-to-install-arm-none-eabi-gdb-on-ubuntu-20-04-lts-focal-fossa).
<br>If you get an error message that arm-none-eabi-gdb does not find `libncursesw` add the following symbolic link.<br>
`sudo ln -s /usr/lib/x86_64-linux-gnu/libncursesw.so.6 /usr/lib/x86_64-linux-gnu/libncursesw.so.5`
2. If your operating system hasn't already installed `python3.8` you have to install it. This can be done by installing `pyenv` to be able to have `python3.8`. For a tutorial on how to get GDB working using pyenv see this answer on [stackoverflow](https://stackoverflow.com/questions/72187185/arm-none-eabi-gdb-cannot-start-because-of-some-python-error). <br>
Be careful when looking at the output of after installing `pyenv`. It might prompt you to add something to `.bashrc`. This could be somehing like:
`[[ -d $PYENV_ROOT/bin ]] && export PATH="$PYENV_ROOT/bin:$PATH"`. Add this to the end of `.bashrc` by running `nano .bashrc` and then save the changes. <br>
Following that you should be able to install `python3.8.*` by running `pyenv install python3.8.*` (The newest release of python 3.8 at the time of writing is 3.8.19).<br>
Then follow the rest of the answer from stack overflow.
Then GDB should work as expected.

As `python3.8` reaches its support end in Oktober 2024 be careful when following this tutorial. You might have to install a different python version than 3.8 for future versions of `gcc-arm-none-eabi`.

