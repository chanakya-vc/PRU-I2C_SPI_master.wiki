# SPI MASTER CONTROLLER
Serial Peripheral Interface or SPI is a serial communication specification used in embedded systems.  It allows communication in full duplex mode, that is,  it allows for simultaneous bi-directional transfer of  data between master and slave. SPI bus is a four wire serial bus and consists of:
* Master Out Slave in(MOSI)
* Master In Slave Out(MISO)
* Clock
* Slave Select(SS)

For more information on SPI, please visit the [wikipedia page] (https://en.wikipedia.org/wiki/Serial_Peripheral_Interface_Bus)

## Features supported by the Firmware
1. All four Clock Phases and Polarity
2. Option of MSB first transfer or LSB  first transfer
3. Multibyte Transfer in one Transaction
4. Option of CS active High or active low
5. Transfer speeds of up to 7Mhz

##Firmware-Driver Interactions

##Steps to compile the driver and Firmware and load it onto a BeagleBone Black
For compiling the driver please follow these steps:

1. Clone the repository:  
`git clone https://github.com/chanakya-vc/PRU-I2C_SPI_master.git`

2. Get the latest cross compiling toolchain:  
`$ wget -c https://releases.linaro.org/components/toolchain/binaries/5.3-2016.02/arm-linux-gnueabihf/gcc-linaro-5.3-2016.02-x86_64_arm-linux-gnueabihf.tar.xz`  

`$ tar xf gcc-linaro-5.3-2016.02-x86_64_arm-linux-gnueabihf.tar.xz`   
`$ export CC=`pwd`/gcc-linaro-5.3-2016.02-x86_64_arm-linux-gnueabihf/bin/arm-linux-gnueabihf- `