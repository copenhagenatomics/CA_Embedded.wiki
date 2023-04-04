## Pre-requisites
You will need the following to program a board successfully. Note there are multiple ways to upload software using command-line tools, but this is intended as a first guide.

* A serial monitor. This guide will use putty but you can use any Serial monitor you prefer. Installation link for [Windows](https://www.putty.org/) for [Arch Linux](https://archlinux.org/packages/extra/x86_64/putty/).
* [STM32CubeProgrammer](https://www.st.com/en/development-tools/stm32cubeprog.html) to upload a .bin or .elf file to the MCU board.
* A USB-C cable.

## Physical setup
This part of the guide explains how to connect to an STM32 MCU board and upload code to that board. 

* Connect a given board with a USB-C cable and identify the port number, e.g. by using the device manager (on Windows). 
* Open a connection to the board using a serial communications program, e.g. “putty” or “ArduinoIDE Serial Monitor”.

## Entering DFU mode
Using putty, choose Serial connection, input the COM port number (on Linux systems it is typically located at /dev/ttyACM0) and a baud rate of 115200, as shown below. Press the “Open” button (red arrow):

![image](https://user-images.githubusercontent.com/72007269/229776462-2c476f79-01b7-47a6-8e4a-6f4964efadd3.png)


The terminal should then open with the following message:

![image](https://user-images.githubusercontent.com/72007269/229785871-e1f5daa6-942c-4870-9086-ed0644ee5cd6.png)

Type "Serial" and hit enter in your monitor. It will show board related information. For a Temperature board it will look something like:

![image](https://user-images.githubusercontent.com/72007269/229786116-b657d36d-cff4-4281-907e-e495c16180d2.png)

To program the board type “DFU” and press enter. This will result in the following message (the dialog box will only occur when working on Windows):

![image](https://user-images.githubusercontent.com/72007269/229786326-6f613a97-33c9-4e0c-9a59-158b7a963024.png)

Dismiss the error message using the “OK” button (red arrow), the message “Entering bootloader mode” should be present (green arrow).

## Uploading the .bin or .elf file
Now open the STM32CubeProgrammer. Pick “USB” programming from the dropdown menu marked with a red arrow. Afterwards refresh the list (blue arrow), choose the USB device (green arrow), most likely there is only one and it is called “USB1”. Finally connect using the connect button (yellow arrow).

![image](https://user-images.githubusercontent.com/72007269/229786893-968e1ed6-7276-4425-8194-7a082dbd7a4a.png)

Navigate to the second tab and pick the relevant .bin or .elf file from your system (red arrow), keep the settings from previously (green arrows) and press the “Start Programming” button (blue arrow).

![image](https://user-images.githubusercontent.com/72007269/229787133-5006a87d-ec91-47db-960e-de757bfe5404.png)

When having programmed the board succesfully the STM32CubeProgrammer will display 4 dialog messages. The messages can be dismissed, as long as there are no error messages, then the programming has been a success.
