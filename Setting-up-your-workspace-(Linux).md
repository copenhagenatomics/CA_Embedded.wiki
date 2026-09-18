# Setting up your workspace for make based STM32 projects (Linux)

## Pre-requisites
* [VS Code](https://code.visualstudio.com/download)
* `arm-none-eabi-gcc`: ARM compiler. Verify version: 14.3.rel1 (as of 12/05/2026)
    * Arch Linux: `sudo pacman -S arm-none-eabi-gcc` [specific version install guide](https://github.com/copenhagenatomics/CA_Embedded/wiki/Setting-up-your-workspace-(WSL)#installing-arm-compiler)
    * Ubuntu: [Follow this guide](https://github.com/copenhagenatomics/CA_Embedded/wiki/Setting-up-gcc%E2%80%90arm%E2%80%90none%E2%80%90eabi-Ubuntu-(Done-on-22.04))
    * Debian: `sudo apt-get install gcc-arm-none-eabi`  
* `openocd`: for debugging in VS Code.
    * Arch Linux: `sudo pacman -S openocd`
    * Ubuntu: `sudo apt-get install openocd`
    * Debian: `sudo apt install openocd`  
* `make`: for compiling the projects.
    * Arch Linux: `sudo pacman -S make`
    * Ubuntu: `sudo apt-get install make`
    * Debian: `sudo apt install make`  

### Installation validation
Ensure `arm-none-eabi-gcc`, `openocd` and `make` are recognized from your terminal by running

* `arm-none-eabi-gcc --version`
* `openocd --version`
* `make --version`

## Setting up the VS Code workspace
In VS Code the following extensions are needed to be able to run and debug projects.  

* [C/C++ Extension Pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools-extension-pack) (note: works only with official Microsoft VS Code releases)
* [Cortex-Debug](https://marketplace.visualstudio.com/items?itemName=marus25.cortex-debug) 
* [Clang-Format](https://marketplace.visualstudio.com/items?itemName=marus25.cortex-debug)
* [LinkerScript](https://marketplace.visualstudio.com/items?itemName=ZixuanWang.linkerscript) (note: not necessary, but nice to have when working with the FLASH layout). 

In VS Code you can add the extensions by clicking the Extensions tab (red arrow) below and search for the extensions above in the field (green arrow) as shown in the picture below.

<p align="center">
  <img width="650" src="https://user-images.githubusercontent.com/72007269/231733697-f4d8dba1-af3f-40ff-aeb0-995bc8e6d077.png">
</p>

-----------

**NOTE: On some Linux systems VS Code does not have the extension packs available through the extension manager. If that is the case download the .vsix files and import them to VS Code manually as shown below. If not, then go the bottom of the page.**

* Link to [C/C++ Extension Pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools-extension-pack) .vsix file.
* Link to [Cortex-Debug](https://marketplace.visualstudio.com/items?itemName=marus25.cortex-debug) .vsix file.
* Link to [LinkerScript](https://marketplace.visualstudio.com/items?itemName=ZixuanWang.linkerscript) .vsix file.

Click 'Download Extension' as indicated by the green arrow.

<p align="center">
  <img width="650" src="https://user-images.githubusercontent.com/72007269/232017508-900640d6-b137-4fb8-acc0-fb0d8ce4d815.png">
</p>


In VS Code click the Extension tab (red arrow). Click the three dots in the top right (green arrow). Click "Install from VSIX..." (blue arrow). Choose the extensions from your download location.

<p align="center">
  <img width="650" src="https://user-images.githubusercontent.com/72007269/232018205-efdcf2e4-572d-4247-b8d8-c069e0d98d0c.png">
</p>

You should now be setup for building, flashing and debugging from VS Code. Follow [this guide](https://github.com/copenhagenatomics/CA_Embedded/wiki/Building,-uploading-and-debugging-in-VS-Code) for an in-depth guide of working in VS Code.