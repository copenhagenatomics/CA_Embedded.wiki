## Pre-requisites
Prior to working with the source-code your workspace must be set up correctly. If you haven't setup your workspace follow either the [Windows guide](https://github.com/copenhagenatomics/CA_Embedded/wiki/Setting-up-your-workspace-(Windows)) or the [Linux guide](https://github.com/copenhagenatomics/CA_Embedded/wiki/Setting-up-your-workspace-(Linux)) first.

## Running and building projects

### Building projects
For building the project in VS Code you simply need to open a terminal inside VS Code and run `make`. You need to be located in the top directory of the board you want to build i.e. if you want to build the code for the Temperature board project you need to be located inside the "Temeprature" folder in the terminal. 

### Flashing MCUs using the ST-link
For flashing an MCU using the ST-link you need to connect the board to an ST-link. In the terminal in VS code you enter the command `make flash`. After the terminal stops outputting building information you can disconnect your board and connect it to a serial connection to see the output.

### Debugging the code
Connect the board to your computer via an ST-link. Ensure that the `DEBUG` tag in the Makefile is set to 1. Run `make` to compile a debug build of the program. Hit `F5` and put in breakpoints as needed. The debugging tool works as the standard VS Code debugging setup.
