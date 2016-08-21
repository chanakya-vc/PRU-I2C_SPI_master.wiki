#I2C Master Controller
Inter Integrated Circuit or I2C is serial communication specification that only uses a two wire bus. It allows for half duplex multi-master multi-slave communication. It's data transfer rate is much slower than SPI and is used for attaching slow peripherals to microprocessors. The two wires required for I2C communication are:
+ Serial Data or SDA
+ Serial Clock or SCK

Each transaction on the SDA begins with a start condition and ends with the stop condition. 
For more information please visit the [wikipedia page](https://en.wikipedia.org/wiki/I%C2%B2C)

##Features supported by the Firmware
+ Firmware supports Master Mode only. An external NPN transistor would have to be used to pull down the SDA and SCK.

+ Firmware implements clock stretching so as to allow slaves to hold down SCK, in case they are unable to to sample at the speed of the master.

+ 7 bit addressing mode.

+ Multiple Bytes can be transferred. The firmware implements repeated start condition.

+ Firmware also takes care of the delay that is required in transitions of the SDA and SCK, so that the slave can properly register the changes that have occurred in both these lines.


##Firmware-Driver Interactions
 
##Future Goals

+ Implement 10 bit addressing mode. This would allow for more number of slaves being connected on the same bus.

+ Allow for multi-master support. A function that checks for arbitration between different masters would have to be coded.

+ Shift the entire data transfer mechanism to DMA. Currently it is based on ioread/iowrite which poses serious limitations to the amount of data that can be transferred from the driver to the firmware. The maximum data that can be written to the firmware at a given time is 64 bits(limited by iowrite64()). Additional logic has to be coded so as to parse the input buffer and then write to the firmware. For multi byte transfer in one transaction, the driver continuously polls certain memory locations for flags set up by the firmware. After the firmware has successfully bit banged 8 bits of data, the driver again parses the input buffer and sends in the next 8 bits. DMA with its own clock would be more efficient and would not consume so many processor resources. It would allow the entire buffer to be passed to the firmware and let it parse the buffer.

+ The code for I2C has not yet been tested for an actual slave device. I hope to accomplish this as soon as possible post GSOC. 