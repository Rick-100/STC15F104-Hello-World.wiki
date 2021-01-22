# STC15F104-Hello-World wiki

[Youtube video](https://youtu.be/gaVRgpdsOGk)

This is an extension of my [Hourglass Kit Firmware project](https://github.com/Rick-100/STC-hourglass-kit/wiki) where I wrote some c code in and compiled it with SDCC. This project is to program the STC15F104 mcu with a 'Hello World' program. In this case it will blink an led and print 'HI' to a terminal program. For ease I used the terminal window in the STC-ISP software that is used to program the chip.  The only hardware required to program the STC mcu is a USB to TTL serial converter like the CH340. The programming details are in the wiki for the hourglass firmware.

There are two programs. The hello.c program just prints 'HI' at 2400 baud on P3.1 every second. It also toggles an led on P3.3. You have to choose 12 MHz as the clock in the STC-ISP program for the timing to be right. the hello_num_1.c program adds some functions for printing numbers in different radix. It reads the P3 pin states and prints them in binary every second. This chip doesn't have a hardware uart so the serial port is bit-banged using delay loops. I didn't want to use timers or interrupts since I might want to use them for something else. The delay loops is created with inline assembly language. I'm no expert on C or assembly so use at your own risk. These programs are just intended as a starting point for these litlle chips. 

In the video I have the switch wired to P3.5 instead of P3.4 as shown in the schematic. That's why bit 5 of the binary number is 0 when the switch is pressed instead of bit 4.

## Hardware schematic
![](https://github.com/Rick-100/STC15F104-Hello-World/blob/main/Images/STC_prog_schem.png)

