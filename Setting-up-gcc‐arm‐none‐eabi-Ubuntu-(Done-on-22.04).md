1. For setting up gcc-arm-none-eabi follow this [tutorial](https://askubuntu.com/questions/1243252/how-to-install-arm-none-eabi-gdb-on-ubuntu-20-04-lts-focal-fossa).
Additionally add another symbolic link so that gcc-arm-none-gdb works.
`sudo ln -s /usr/lib/x86_64-linux-gnu/libncursesw.so.6 /usr/lib/x86_64-linux-gnu/libncursesw.so.5`
1. Following that install 'pyenv' to be able to have python3.8.
For that see this answer on [stackoverflow](https://stackoverflow.com/questions/72187185/arm-none-eabi-gdb-cannot-start-because-of-some-python-error). 
Add `[[ -d $PYENV_ROOT/bin ]] && export PATH="$PYENV_ROOT/bin:$PATH"` to the end of `.bashrc` by running `nano .bashrc`. This will also be shown in the terminal when you try running `gcc-arm-none-gdb --version`.
Following that you should be able to install python3.8.19 by running pyenv install python3.8.19.
Then follow the rest of the answer from stack overflow.

