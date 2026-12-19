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
The introduces the ST7735R TFT LCD screen. The lab focuses on implementing Serial Peripheral Interface (SPI) communication protocol to allow the MSP432 to communicate with the ST7735R. The EUSCI_A3 module is configured to SPI mode so the MSP432 can trasmit commands and pixel data to the LCD screen. The LCD screen is configurede to display messages and images.

The LCD screen is an adafruit product that can display up to 18 bit color and is a 128 x 160 pixel display.

The colored image is stored in the flash memory of the MSP432 as an array of 16-bit pixels and displayed on the LCD.

The lab also uses the Sobel edge detection algorithm to identify edges within an image. The image is converted to grayscale and identifies edges by scanning for sharp jumps in brightness between two neighboring pixels. 

## Components Used:
* MSP432 LaunchPad
* USB-A to Micro-USB Cable
* breadboard
* USB-A to Micro-USB cable
* Jumper Wires (8)
* 1.8" Color TFT LCD Display(ST7735R)

## Analysis and Results:

The lab involved initializing eUsci-a module for SPI communication with the LCD through the EUSCI_A3_SPI_Init function.

The main function intialized the LCD and ran three LCD tests. It also applied the Sobel edge detection algorithm to the cat image.

The first test was a character test that displayed the text, "charTest" in four different sizes with each character in different colors.

The second test was a graphics test that displayed a cubic and linear function.

Lastly, the third test was a shapes test that had eight color bars. It also displayed a white border around the screen and a fan of green lines. At the bottom consist of a red circle, yellow circle and a blue square.

After the tests, the cat image was displayed with the label, "Current: Original" at the top of the screen. When the S2 button is pressed on the MSP432, the edge-dtected image is displayed with the label "Current: Edges." The edges are highlight in white while the non-edges appear dark. The user could press S1 button to display the original image again.

The task for the lab involved two parts. The first task was to include the pikachu image when pressing the S1 button. The user can cycle through the images, cat and pikachu. When S1 is pressed, the cat would be displayed and pressing it once again would display the pikachu image. The S2 button retained the same functionality and turned the current image into the edge detected image. 

The next task was to update button S2 that if button S2 was pressed, it would show the edge detected image. However, when pressed again, it would show a new screen that printed our name in the top half and our favorite color in the bottom half. The function, Display_Name_And_Color(), was called to execute this feature.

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
