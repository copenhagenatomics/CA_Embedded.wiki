## Pre-requisites
You will need the following to setup a project as a make-based project.

* [STM32CubeMX](https://www.st.com/en/development-tools/stm32cubemx.html) to setup the MCU pinout.
* [VS Code](https://code.visualstudio.com/download) for running the project.
* You should already have completed the [guide](https://github.com/copenhagenatomics/CA_Embedded/wiki/Setting-up-your-workspace) to setup VS Code correctly. 

## Create a new basic project
1. Create a new folder in the location of your local repository (CA_Embedded/STM32/YourProjectName)
2. Open the STM32CubeMX tool. Create a new project in the "File->New Project..." menu.
3. Choose the relevant MCU in the MCU Selector and hit "Start Project".
4. Configure the pinout and clock to match your physical board.
5. Go into the "Project Manager" tab. In "Project Name" write in the name corresponding to your folder name chosen in step 1. 
6. Choose 'Makefile' in the "Toolchain / IDE" drop down menu. 
7. Hit "Generate Code". 
8. Open VS Code in the 'YourProjectName'-folder. 
9. Open a new terminal and type 'make'. The basic project should be building now. 

In the next steps you will setup your project to use the CA Library functions and enable debugging in VS Code.  


## Setting up VS Code and library functionalities

### Setting up VS Code environment for debugging
1. On the top-level inside of your project create a folder called '.vscode'
2. Copy the `launch.json` and `c_cpp_properties.json` shown below. In the `launch.json` file update the `executable` field to "./build/YourProjectName.elf". You also need to ensure the `device` field matches your MCU as well as changing the `svdFile` to match the SVD file for your MCU. E.g. for a project using the STM32F401CCU6 MCU your `launch.json` file should look like:

`launch.json`:

```json
{
    "version": "2.0.0",
    "configurations": [{
        "name": "Cortex Debug",
        "cwd": "${workspaceRoot}",
        "executable": "./build/YourProjectName.elf",
        "request": "launch",
        "type": "cortex-debug",
        "servertype": "openocd",
        "device": "STM32F401CCU6",
        "configFiles": [
            "interface/stlink-v2.cfg",
            "target/stm32f4x.cfg"
        ],
        "svdFile": "STM32F401.svd",
        "showDevDebugOutput": "raw"
    }]
}
```

3. Below is an example of a bare-bones `c_cpp_properties.json`. It includes the standard libraries that allow you to communicate with a board over USB. Your project may need the ADC, a connection to SPI or I2C peripheral in which case you will have to add those libraries to your `c_cpp_properties.json` file. Ensure that you are using the correct MCU in the `defines` and `compilerArgs` sections. Update both for the Linux and Windows sections.

`c_cpp_properties.json`:

```json
{
    "configurations": [
        {
            "name": "Linux",
            "includePath": [
                "${workspaceFolder}/**",
                "${workspaceFolder}/../Libraries/circularBuffer/**",
                "${workspaceFolder}/../Libraries/FLASH_readwrite/**",
                "${workspaceFolder}/../Libraries/jumpToBootloader/**",
                "${workspaceFolder}/../Libraries/USBprint/**",
                "${workspaceFolder}/../Libraries/Util/**"
            ],
            "defines": [
                "_DEBUG",
                "UNICODE",
                "_UNICODE",
                "USE_HAL_DRIVER",
                "STM32F401xC"
            ],
            "compilerPath": "/usr/bin/arm-none-eabi-gcc",
            "cStandard": "c17",
            "cppStandard": "c++17",
            "intelliSenseMode": "gcc-arm",
            "compilerArgs": [
                "-mcpu=cortex-m4",
                "-mthumb"
            ]
        },
        {
            "name": "Windows",
            "includePath": [
                "${workspaceFolder}/**",
                "${workspaceFolder}/../Libraries/circularBuffer/**",
                "${workspaceFolder}/../Libraries/FLASH_readwrite/**",
                "${workspaceFolder}/../Libraries/jumpToBootloader/**",
                "${workspaceFolder}/../Libraries/USBprint/**",
                "${workspaceFolder}/../Libraries/Util/**"
            ],
            "defines": [
                "_DEBUG",
                "UNICODE",
                "_UNICODE",
                "USE_HAL_DRIVER",
                "STM32F401xC"
            ],
            "compilerPath": "${env:ARMGCC_DIR}/arm-none-eabi-gcc.exe",
            "cStandard": "c17",
            "cppStandard": "c++17",
            "intelliSenseMode": "gcc-arm",
            "compilerArgs": [
                "-mcpu=cortex-m4",
                "-mthumb"
            ]
        }
    ],
    "version": 4
}
```
