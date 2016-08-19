# EXPOSING THE PROGRAMMABLE REAL TIME UNIT(PRU) AS A SPI AND I2C MASTER CONTROLLER
This project was aimed to expose the PRU as a SPI and I2C master controller by writing Device Drivers on the side of the ARM side and Firmware code on the PRU side. This would provide extra serial interfaces without additional hardware controllers or wasting valuable CPU cycles in bit-banging. 

This project was done as a part of Google Summer of Code-2016 under BeagleBoard.org. All the code written is available  free to the public under GPL v2, but is also subject to reproduction of the copyright notices and conditions written on top of the source code files.
The details of implementation are discussed in subsequent pages. 

For more information about the project please visit www.vaibhavchoudhary.com  