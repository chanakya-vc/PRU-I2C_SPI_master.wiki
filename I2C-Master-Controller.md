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

+DMA

+The code for I2C has not yet been tested for an actual slave device. I hope to accomplish this as soon as possible post GSOC. 