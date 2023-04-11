## Pre-requisites
You will need the following to setup a project as a make-based project.

* [STM32CubeMX](https://www.st.com/en/development-tools/stm32cubemx.html) to setup the MCU pinout.
* [VS Code](https://code.visualstudio.com/download) for running the project.
* You should already have followed the [guide](https://github.com/copenhagenatomics/CA_Embedded/wiki/Setting-up-your-workspace) to setup VS Code correctly. 

## Create a new basic project
1. Create a new folder in the location of your local repository (CA_Embedded/STM32/YourProjectName)
2. Open the STM32CubeMX tool. Create a new project in the File->New Project... menu.
3. Choose the relevant MCU in the MCU Selector and hit "Start Project".
4. Configure the pinout and clock to match your physical board.
5. Go into the "Project Manager" tab. In "Project Name" write in the name corresponding to your folder name chosen in step 1. 
6. Choose 'Makefile' in the Toolchain / IDE drop down menu. 
7. Hit 'Generate Code'. 
8. Open VS Code in the 'YourProjectName'-folder. 
9. Open a new terminal and type 'make'. The basic project should be building now. 

In the next steps you will setup your project to use the CA Library functions and enable debugging in VS Code.  


## Setting up VS Code and library functionalities


