## WSL installation

Tested on Windows 11 (should work on Windows 10 but WSL might not be installed by default)
* Open a terminal
```
wsl --install -d Ubuntu
```
* Choose username and password for Linux system (can be different from Windows)

**Note:**
You might get an error telling you that Virtualization is not enabled, in that case, you need to activate it in the BIOS of the computer.
You can also be asked to restart your computer.

## Installing required packages in WSL
Once inside the Linux subsystem (you can reopen it from the Start Menu, look for Ubuntu), type the following commands:
```
sudo apt update && sudo apt upgrade
```
```
sudo apt install python3 cmake build-essential checkinstall zlib1g-dev libssl-dev wget make clang-format -y
```

## Installing ARM compiler
- Download, decompress and create links to the compiler:
```
sudo wget -q https://developer.arm.com/-/media/Files/downloads/gnu/14.3.rel1/binrel/arm-gnu-toolchain-14.3.rel1-x86_64-arm-none-eabi.tar.xz -O /usr/share/arm-gnu-toolchain-14.3.rel1-x86_64-arm-none-eabi.xz
```
```
sudo tar -xf /usr/share/arm-gnu-toolchain-14.3.rel1-x86_64-arm-none-eabi.xz -C /usr/share/
sudo ln -s /usr/share/arm-gnu-toolchain-14.3.rel1-x86_64-arm-none-eabi/bin/arm-none-eabi-gcc /usr/bin/arm-none-eabi-gcc
sudo ln -s /usr/share/arm-gnu-toolchain-14.3.rel1-x86_64-arm-none-eabi/bin/arm-none-eabi-g++ /usr/bin/arm-none-eabi-g++
sudo ln -s /usr/share/arm-gnu-toolchain-14.3.rel1-x86_64-arm-none-eabi/bin/arm-none-eabi-gdb /usr/bin/arm-none-eabi-gdb
sudo ln -s /usr/share/arm-gnu-toolchain-14.3.rel1-x86_64-arm-none-eabi/bin/arm-none-eabi-size /usr/bin/arm-none-eabi-size
sudo ln -s /usr/share/arm-gnu-toolchain-14.3.rel1-x86_64-arm-none-eabi/bin/arm-none-eabi-objcopy /usr/bin/arm-none-eabi-objcopy
```
- Remove archive:
```
sudo rm /usr/share/arm-gnu-toolchain-14.3.rel1-x86_64-arm-none-eabi.xz
```

- Verify the installation:
```
arm-none-eabi-gcc --version
arm-none-eabi-g++ --version
arm-none-eabi-gdb --version
arm-none-eabi-size --version
```

## Setup SSH key for GitHub
- Run:
```
ssh-keygen -t ed25519 -C "your_email@example.com"
```
- Name the key (github_key for example) and press Enter
- Enter a password (optional)
- Add SSH key to SSH agent:
```
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/github_key
```
- Copy your public key to your clipboard:
```
cat ~/.ssh/github_key.pub
```
- Add the SSH key to GitHub by pasting it (Settings/SSH and GPG keys/New SSH Key)
- Test the connection by running:
```
ssh -T git@github.com
```
- Create an ssh config file:
```
nano ~/.ssh/config
```
- Paste the following into it, then save and close (CTRL+S, CTRL+X)
```
Host github.com
        AddKeysToAgent yes
        IdentityFile ~/.ssh/github_key
```
- Define git username and email:
```
git config --global user.name "GitHub_username"
git config --global user.email "your_email@example.com"
```

## Preparing VS Code
- Open VS Code
- Click on the bottom left button and select "Connect to WSL"
- Wait that it installs the required dependencies
- Install the following extensions in VS Code: Clang-Format, CMake Tools, C/C++ Extension Pack