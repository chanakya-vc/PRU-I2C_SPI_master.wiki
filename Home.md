# EXPOSING THE PROGRAMMABLE REAL TIME UNIT(PRU) AS A SPI AND I2C MASTER CONTROLLER

+ [Introduction] (https://github.com/chanakya-vc/PRU-I2C_SPI_master/wiki/Home/#introduction)
+ [SPI Master Controller] (https://github.com/chanakya-vc/PRU-I2C_SPI_master/wiki/SPI-Master-Controller#spi-master-controller)
+ [I2C Master Controller] (https://github.com/chanakya-vc/PRU-I2C_SPI_master/wiki/I2C-Master-Controller#i2c-master-controller)
+ [Code Source Files] (https://github.com/chanakya-vc/PRU-I2C_SPI_master/tree/master)
+ [Introductory video to my project](https://www.youtube.com/watch?v=fyaebfssmyE)
+ [Final Report](https://github.com/chanakya-vc/GSOC_DRIVER_IMG/blob/master/Report_revised.pdf)

## Introduction
This project was aimed to expose the PRU as a SPI and I2C master controller by writing Device Drivers on the side of the ARM side and Firmware code on the PRU side. This would provide extra serial interfaces without additional hardware controllers or wasting valuable CPU cycles in bit-banging. 

This project was done as a part of Google Summer of Code-2016 under BeagleBoard.org. All the code written is available  free to the public under GPL v2, but is also subject to reproduction of the copyright notices and conditions written on top of the source code files.
The details of implementation are discussed in subsequent pages. 

For more information about the project please visit www.vaibhavchoudhary.com  

## Brief Project Timeline
+ During the initial few weeks, I tried to first write a simple firmware that only
consisted of MOSI and clock. My aim was to observe the frequency at which this
firmware worked and also to familiarize myself with the registers and the
architecture of the PRU.
  1. Initially I was stuck with understanding how to actually write expressions in
my code that would allow me to toggle bits on the __R30 and__R31 register.
I also spent some time studying the ARM TRM. I also followed PRU Hands
on Lab for examples of firmware for the PRU.
 
  2. The next challenge was to compile the firmware and write a makefile for
the same. I adopted a makefile from the examples given in the PRU Code
Generation tools and modified it to compile the firmware that I had written
for the project.

+ After successfully compiling the firmware, I started working on writing a simple
char driver in order to send data from the userland and have the firmware
successfully bitbang it.
  1. I studied about ioremap function and understood iowrite8() and ioread8()
functions. I also researched on virtual and real memory.

  2. I spent some time researching about the exact memory addresses of the
shared memory local to the PRU-ICSS.

+ The next step was to write a driver using the SPI subsystem. I initially wrote the
driver for a single byte transfer per transaction and later added multibyte transfer.
The driver wrote the MOSI data along with parameters into memory locations
which was picked up by the firmware. Also, flags were set up in the memory which
were polled by the firmware and driver to let them know that data transfer had
occurred.
  1. Another problem was to figure out a way to call the probe function of the
driver. The ideal way was to make the firmware virtio compliant and let
virtio subsystem do the job.  However, my mentors suggested that due to
the time constraints of GSOC, I should hack the rproc and call the probe
function from there. Another option was to write a simple device tree file
and let it call the probe function. I chose the latter and with the help of my
mentors, wrote a device tree file.

+ After completing the SPI , I started coding for I2C. The I2C driver implements most
of the features that I mentioned in my proposal. Since, I had figured out the basics
while coding for SPI, coding for I2C was mostly about getting the logic and the
transfer rate right.
  1. 7 bit addressing mode: Since the slave address is a buffer of 16 bits, I had
to write code that only read bits 0-6 and ignored the rest.

  2. I2C delay: The minimum time that the clock should hold so that the
changes are propagated and correctly detected by the slave is 4.7
microseconds. I took a base time of 5 microseconds and accordingly added
the delay loop.

## Conclusion
I would like to thank all my mentors for giving me the opportunity to work on this project. I have learnt a lot in these three months and have really enjoyed doing this project. It's been a wonderful experience being a part of the BeagleBoard Community and learning from all of you.

This aim of this project was to provide extra serial interfaces to the BeagleBone without
the need to buy extra hardware controllers. This project would make it possible to
connect a variety of sensors/shift registers and EEPROM to the BeagleBone. I believe it
meets the most of the original aim and implements most of the features that I had
proposed. I hope that the project will be helpful to the community at large and cut down
on the cost of interfacing various sensors with BeagleBone Black. I hope to continue to
work on my project after GSOC ends and improve upon the code that I have written.  