## Pre-requisites
You will need the following to program a board successfully using an ST-link. Typically, you will only want to upload code to an MCU board using an ST-link the very first time you program a board. Afterwards, it can be more easily programmed using DFU over USB. Click [here](https://github.com/copenhagenatomics/CA_Embedded/wiki/Uploading-code-to-an-MCU-board-with-DFU) for a guide on how to program an MCU board with DFU.

* A serial monitor. This guide will use putty but you can use any Serial monitor you prefer. Installation link for [Windows](https://www.putty.org/) for [Arch Linux](https://archlinux.org/packages/extra/x86_64/putty/).
* [STM32CubeProgrammer](https://www.st.com/en/development-tools/stm32cubeprog.html) to upload a .bin or .elf file to the MCU board.
* An ST-link.
* [ST-link driver](https://www.st.com/en/development-tools/stsw-link009.html)  (Normally included by STM32CubeProgrammer - only download if the 'Setup of STM32CubeProgrammer' section fails). 


## ST-link setup
The ST-link is used to connect to the unprogrammed STM32. The ST-link should be connected to the clamp as shown in the following images:

![image](https://user-images.githubusercontent.com/72007269/229794247-86aff2dc-e3e1-4ad1-89fa-726618cc9c0c.png)
![image](https://user-images.githubusercontent.com/72007269/229794493-e14bac2c-32fe-46ff-9ba9-d8428391b7d2.png)
![image](https://user-images.githubusercontent.com/72007269/229794354-9540a183-49ed-41f6-a93f-5a156baf1349.png)

**NB! The colors of the wires on the provided ST-link might not be 1:1 to the picture shown, however it should be connected in the same way.**

## Setup of STM32CubeProgrammer
Open up the STM32CubeProgrammer. It should look something like this:

![image](https://user-images.githubusercontent.com/72007269/229794999-9033d503-1d55-4c01-bf19-1f39fb244756.png)

Connect the provided ST-link to your PC and press the marked button on the picture below (red arrow), the dropdown menu should change form “No ST-link detected” to a serial number:

![image](https://user-images.githubusercontent.com/72007269/229795302-e1d4b1f8-c062-4d18-b7b7-cefe30d859d9.png)

**NB! If this does not happen, try to reconnect the ST-link and press the button again.** If it still does not appear you may need the [ST-link driver](https://www.st.com/en/development-tools/stsw-link009.html) that usually comes with the STM32CubeProgrammer. 

## Connecting to the STM32 MCU Board
The ST-link is connected to the board and subsequently the STM32 as shown in the following image. The LED indicates that the power is connected correctly. **Before attaching the ST-link to your board ensure that the wiring of the ST-link corresponds with the board i.e. 3V3 and GND are correctly wired compared to your specific board.**

![image](https://user-images.githubusercontent.com/72007269/229796009-824929da-f2ea-4f2c-8ebf-60f73177b710.png)

You should now be able to connect to the STM32, using the “Connect”-button (red arrow) in the picture below:

![image](https://user-images.githubusercontent.com/72007269/229796449-400e9c60-1492-4967-9c9c-2a1509da0c7c.png)

Once a successful connection to the STM32 has been made it should look the following image. You might be on a different tab (left side panel), but log in the bottom should indicate that a connection has been established successfully.

![image](https://user-images.githubusercontent.com/72007269/229796627-477884bd-d3f3-4075-b4e5-a16c43913d8d.png)

**NB! In some cases the ST-link must be connected/reconnected after it is clamped onto the board, if connection is refused try this.**

## Uploading software to the board
When connection is made navigate to the second tab by pressing the marked button (red arrow):

![image](https://user-images.githubusercontent.com/72007269/229797317-dc361218-5346-44db-87fd-b6db2c4e862a.png)

After navigating to the tab, set the options marked with the green arrows, note that the file path should point to the .bin or .elf file you want to upload. When this is set the programming can begin by pressing the “Start Programming”-button, as marked below (red arrow). Once a successful programming has taken place the program will give the three messages marked 1, 2 and 3.

![image](https://user-images.githubusercontent.com/72007269/229797582-dc955a40-9220-47df-9da1-229c72e18b66.png)

The connection to the board can now be terminated by pressing disconnect, and the clamp can be dismounted from the board. You should now be able to connect the board to your system via a USB-C cable an see the output using a Serial monitor.

## ST-link programming - special cases (debugging)
This section describes some of the common special cases seen when first programming the STM32’s.

### “Read data protection”-error
The most common case is the chip being read protected, this can be seen by the program giving the following error message upon connection to the chip:

![image](https://user-images.githubusercontent.com/72007269/229798179-b82b1471-45a1-421b-be63-5778bd2b2d9c.png)

To remove this message and be able to program the board, navigate to the third tab (red arrow) and open the “Read Out Protection”-dropdown (green arrow). Then pick “AA” in the RDP dropdown menu (blue arrow) and press the “Apply”-button (yellow arrow). This should give the message marked with a black arrow. This can be seen in the picture below:

![image](https://user-images.githubusercontent.com/72007269/229798515-9c9ef82b-0380-4579-b1d9-d71e11d22955.png)

When this RDP-error is resolved the board can be programmed as previously described.



