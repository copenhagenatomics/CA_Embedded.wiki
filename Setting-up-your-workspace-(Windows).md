# Setting up your workspace for make based STM32 projects (Windows)

## Pre-requisites
* VS Code
* [ST-link driver](https://www.st.com/en/development-tools/stsw-link009.html) (Not available for Windows 11)
* Compiler: `arm-none-eabi-gcc`. Download link for [Windows](https://developer.arm.com/Tools%20and%20Software/GNU%20Toolchain), for [Arch Linux](https://archlinux.org/packages/community/x86_64/arm-none-eabi-gcc/).
* `openocd` for debugging in VS Code. Download link for [Windows](https://gnutoolchains.com/arm-eabi/openocd/), for [Arch Linux](https://archlinux.org/packages/community/x86_64/openocd/).
* `make` for compiling the projects. Download link for [Windows](https://gnuwin32.sourceforge.net/packages/make.htm) (choose 'Complete package, except sources'), for [Arch Linux](https://archlinux.org/packages/core/x86_64/make/).

On Linux system simply run the installation command for the three packages through your package manager after which you can move to 'Installation validation'. For Windows follow the next steps.

### OpenOCD installation
On Windows `openocd` will go into your download folder as a zip-file. Unzip the package. Enter the unzipped folder where you will find another folder called `OpenOCD-xx-yy` where xx and yy denotes the version you downloaded. Move that directory to `C:\Program Files (x86)\`. 

### Compiler installation on Windows
The GNU ARM embedded toolchain installation file will be located in your downloads folder. Click the install file. You should use the settings shown below

<p align="center">
  <img width="550" src="https://user-images.githubusercontent.com/72007269/231735542-e75371ee-7993-4f9e-a61c-ac2cd48eb69b.png">
</p>

### Make installation
Locate the make installation file typically in your downloads folder. Simply run the installation file with default settings.

## Setting up environment variables (Windows only)
Open your environment variables by pressing the Windows-key and typing 'system'. Press "Advanced system settings" (red arrow).

<p align="center">
  <img width="450" src="https://user-images.githubusercontent.com/72007269/231737802-9cccc0eb-4f58-4b94-b66f-f324ac646053.png">
  <img width="450" src="https://user-images.githubusercontent.com/72007269/231739202-3c9429df-823e-4d76-a8b5-e6e504fa528d.png">
</p>

Press the environment variables buttons (red arrow) as shown below.

<p align="center">
  <img width="350" src="https://user-images.githubusercontent.com/72007269/231737722-82ae496d-f6f4-4c03-bd45-71415a14340b.png">
</p>

You need to create an environment variable named `ARMGCC_DIR` and `OPENOCD_SCRIPTS` in the user variables. Press "new...". The `ARMGCC_DIR` variable should be filled with the path the ARMGCC bin directory (typically `C:\Program Files (x86)\GNU Arm Embedded Toolchain\10 2021.10\bin`). The `OPENOCD_SCRIPTS` should point to the scripts folder (typically `C:\Program Files (x86)\OpenOCD-20230202-0.12.0\share\openocd\scripts`)

<p align="center">
  <img width="550" src="https://user-images.githubusercontent.com/72007269/231742621-e08033c6-ed57-4e1d-aa51-c4551f9a572c.png">
</p>

Then you need to add 4 elements into the user 'Path' variable. A reference to the`%ARMGCC_DIR%` and `%OPENOCD_SCRIPTS%` defined before as well as the path to the bin directories of OpenOCD and Gnu.

<p align="center">
  <img width="1000" src="https://user-images.githubusercontent.com/72007269/231743362-a47f3a8c-a6b3-49ed-b776-6c23d96e014a.png">
</p>

### Installation validation
Ensure `arm-none-eabi-gcc`, `openocd` and `make` are recognized from your terminal by running

* `arm-none-eabi-gcc --version`
* `openocd --version`
* `make --version`

## Setting up the VS Code workspace
In VS Code the following extensions are needed to be able to run and debug projects.

* C/C++ Extension Pack
* Cortex-Debug
* LinkerScript (Not necessary, but nice to have when working with the FLASH layout)

In VS Code you can add the extensions by clicking the Extensions tab (red arrow) below and search for the extensions above in the field (green arrow) as shown in the picture below.

<p align="center">
  <img width="850" src="https://user-images.githubusercontent.com/72007269/231733697-f4d8dba1-af3f-40ff-aeb0-995bc8e6d077.png">
</p>



## Running and building projects

### Building projects
For building the project in VS Code you simply need to open a terminal inside VS Code and run `make`. You need to be located in the top directory of the board you want to build i.e. if you want to build the code for the Pressure board project you need to be located inside the "Pressure" folder in the terminal. 

### Flashing MCUs using the ST-link
For flashing an MCU using the ST-link you need to connect the board to an ST-link. In the terminal in VS code you enter the command `make flash`. After the terminal stops outputting building information you can disconnect your board and connect it to a serial connection to see the output.

### Debugging the code
Connect the board to your computer via an ST-link. Ensure that the `DEBUG` tag in the Makefile is set to 1. Run `make` to compile a debug build of the program. Hit `F5` and put in breakpoints as needed. The debugging tool works as the standard VS Code debugging setup.
