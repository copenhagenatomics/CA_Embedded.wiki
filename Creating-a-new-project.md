## Pre-requisites

You will need the following to setup a project as a make-based project.

- [STM32CubeMX](https://www.st.com/en/development-tools/stm32cubemx.html) to setup the MCU pinout.
- [VS Code](https://code.visualstudio.com/download) for running the project.
- You should already have completed the [guide](https://github.com/copenhagenatomics/CA_Embedded/wiki/Setting-up-your-workspace) to setup VS Code correctly. 

## Create a new basic project

- Open VS Code at the root of the repository.
- Verify that the Python virtual environment (.venv) is activated. You can create it using `requirements.txt` located in ./CA_Embedded_Libraries.
- Run the following script to generate a new project using the Template: `python ./CA_Embedded_Libraries/util/create_new_project.py`.
- Enter your name and the project name (folder/BoardName will create a new folder in STM32).
- Find the generated project and open the Workspace file.
- You should see 3 sections in the VS Code Explorer: Firmware, Libraries and Tests

## Next steps

- Create a new OTP name for your project in `Libraries/STM32/Util/systeminfo.h` and `Libraries/STM32/Util/systeminfo.c`.
- Verify that the project complies by pressing `CTRL+SHIFT+B` and select `Build Firmware`.
- Verify that the unit tests run by pressing `CTRL+SHIFT+B` and select `Run Unit Tests`.
- Open the .ioc file with Stm32CubeMX and configure the MCU for you project.
- Click on Generate to update the generated code.