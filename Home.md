# EXPOSING THE PROGRAMMABLE REAL TIME UNIT(PRU) AS A SPI AND I2C MASTER CONTROLLER
This project was an attempt to expose the PRU as a SPI and I2C master controller by writing Device Drivers on the side of the ARM side and Firmware code on the PRU side. This would provide extra serial interfaces without additional hardware controllers or wasting valuable CPU cycles in bit-banging. 

## SPI MASTER CONTROLLER
Serial Peripheral Interface or SPI is a serial communication specification used in embedded systems.  It allows communication in full duplex mode, that is,  it allows for simultaneous bi-directional transfer of  data between master and slave. SPI bus is a four wire serial bus and consists of:
* Master Out Slave in(MOSI)
* Master In Slave Out(MISO)
* Clock
* Slave Select(SS)

For more information on SPI, please visit the [wikipedia page] (https://en.wikipedia.org/wiki/Serial_Peripheral_Interface_Bus)

###Features of the code