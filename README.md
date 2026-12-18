# ECE 528/L - Robotics and Embedded Systems with Lab
**CSU Northridge**

**Department of Electrical and Computer Engineering**

## Image Processing Lab
The Image Processing lab interfaces with the following:

* User LEDs and push buttons of the TI MSP432 LaunchPad
* Adafruit 1.8" Color TFT LCD Display with microSD Card Breakout - ST7735R - [Product Link](https://www.adafruit.com/product/358)

The `img` folder contains the source images (`cat.jpg` and `pikachu.png`). They were converted to the
`cat` and `pikachu` arrays in the CCS project using `tools/image_to_st7735.py`.

## Overview
Our final lab introduces us to the ST7735R, a TFT LCD screen. The purpose of this lab is to use SPI to communicate with the TFT LCD screen in order to transmit signals that display messages and images. The ST7735R is an adafruit product, it can display up to 18 bit color and is a 128 x 160 pixel display. The driver we utilize in this lab only sends a 16 bit color through SPI.

## Components Used:
For this lab we used the following components:
* User LEDs of the TI MSP432 LaunchPad
* MSP432 LaunchPad
* USB-A to Micro-USB cable
* Jumper Wires (8)
* 1.8" Color TFT LCD Display(ST7735R)

## Analysis and Results:
For this Lab we did not have to write code for the procedure section, instead we followed the directions. Doing so lead to us being able to see an image on the LCD. Whenever we pressed the S1 button the original image appeared, while when S2 was pressed the edge detection version of the image was shown.

Moving on to the task, there were two parts. The first task asked us to include the pikachu image when we click the S1 button, meaning when S1 is pressed the Cat would appear then pressing it again would result in the pikachu image. The S2 button would remain the same and turn the current image into the edge detection image. After doing this we updated this task so that if button S2 was pressed it would change to show the edges and if pressed again it would show a new screen that printed our Name in the top half and our favorite color in the bottom half. To do this we implemented a given function called Display_Name_And_Color().

## Known Issues or Limitations
No known issues or limitations.

## Author Contribution
* Michael Sanchez
    * Worked on the Tasks
* Gil Gandionco 
    * Verified the tasks worked
## References

* MSP432P4xx SimpleLink™ Microcontrollers
Technical Reference Manual
