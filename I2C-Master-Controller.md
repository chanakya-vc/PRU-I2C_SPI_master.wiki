# I2C Master Controller
Inter Integrated Circuit or I2C is serial communication specification that only uses a two wire bus. It allows for half duplex multi-master multi-slave communication. It's data transfer rate is much slower than SPI and is used for attaching slow peripherals to microprocessors. The two wires required for I2C communication are:
+ Serial Data or SDA
+ Serial Clock or SCL

Each transaction on the SDA begins with a start condition and ends with the stop condition. 
For more information please visit the [wikipedia page](https://en.wikipedia.org/wiki/I%C2%B2C)

## Useful links
+ [NXP'S Documentation about I2C bus specification and user manual](http://www.nxp.com/documents/user_manual/UM10204.pdf)

+ [Using i2c-dev interface for accessing slave devices from usespace](https://www.kernel.org/doc/Documentation/i2c/dev-interface)

+ [Article on I2C drivers](http://www.linuxjournal.com/article/7136)

## Features supported by the Firmware
+ Firmware supports Master Mode only. An external NPN transistor would have to be used to pull down the SDA and SCL.

+ Firmware implements clock stretching so as to allow slaves to hold down SCL, in case they are unable to to sample at the speed of the master.

+ 7 bit addressing mode.

+ Multiple Bytes can be transferred. The firmware implements repeated start condition.

+ Firmware also takes care of the delay that is required in transitions of the SDA and SCL, so that the slave can properly register the changes that have occurred in both these lines.


## Firmware-Driver Interactions
![i2c-driver-firmware interactions](https://github.com/chanakya-vc/GSOC_DRIVER_IMG/blob/ea4014a728e6c6d20d4ec637ea1859802577c7f2/Pru_i2c_driver.png)

+ As explained by the diagram, the firmware continuously polls for the read_or_write flag. As soon as it is non zero, the firmware then reads the address of the slave. The value of the read-or_write flag tells the firmware whether the user wishes to read or write data from/to the slave. After bit banging the address(and receiving the ack bit), the firmware then bitbangs the read_or_write bit. After this, depending on the operation desired, the firmware either receives the data from the slave and writes it to the memory or bit bangs the data being sent by the driver. In case the firmware receives the data from the slave, it sets the sda_read_flag to 1. This is being polled by the driver and as soon as it reads 1, it reads the input buffer. On the other hand, if the driver has to write data to the slave, it writes the value to the memory and then sets the sda_write_flag to 1. The firmware is continuously polling for this flag and on reading 1, it reads the output buffer and bit bangs the data.

+ In case of a multi byte read or write transaction, the driver tells the firmware when to bitbang the stop bit by writing to a flag called stop_bit in the memory.     


![](https://github.com/chanakya-vc/GSOC_DRIVER_IMG/blob/master/Way_to_wire_up_i2c.png)

+ As  explained in the diagram above, the sda and scl lines are pulled high by the Voltage source Vcc. To pull sda or scl low, the clear_sda() or clear_scl() function has to be called. This two functions turn on the GPIO pins thus applying a high voltage on the base of the NPN transistors. This switched on the transistors and current flows through them, thus pulling the line low.

![](https://github.com/chanakya-vc/GSOC_DRIVER_IMG/blob/192232f2b91d5932ec0684e7ec00c102a26d0e4f/Way_to_wire_up_i2c_high.png)

+ On the other hand, applying no voltage on the base, would turn off the transistor. This would leave the sda and scl line pulled high. This would be accomplished by the set_sda() and set_scl() functions. Hence we can pull down the sda and scl lines and then release them again in order to transmit data.     

## Future Goals

+ Implement 10 bit addressing mode. This would allow for more number of slaves being connected on the same bus.

+ Allow for multi-master support. A function that checks for arbitration between different masters would have to be coded.

+ Shift the entire data transfer mechanism to DMA. Currently it is based on ioread/iowrite which poses serious limitations to the amount of data that can be transferred from the driver to the firmware. The maximum data that can be written to the firmware at a given time is 64 bits(limited by iowrite64()). Additional logic has to be coded so as to parse the input buffer and then write to the firmware. For multi byte transfer in one transaction, the driver continuously polls certain memory locations for flags set up by the firmware. After the firmware has successfully bit banged 8 bits of data, the driver again parses the input buffer and sends in the next 8 bits. DMA with its own clock would be more efficient and would not consume so many processor resources. It would allow the entire buffer to be passed to the firmware and let it parse the buffer.

+ The code for I2C has not yet been tested for an actual slave device. I hope to accomplish this as soon as possible post GSOC. 

## Steps to compile the driver and Firmware and load it onto a BeagleBone Black
For compiling the driver please follow these steps:

+ Get the latest cross compiling toolchain:  
```bash
$ wget -c https://releases.linaro.org/components/toolchain/binaries/5.3-2016.02/arm-linux-gnueabihf/gcc-linaro-5.3-2016.02-x86_64_arm-linux-gnueabihf.tar.xz  
$ tar xf gcc-linaro-5.3-2016.02-x86_64_arm-linux-gnueabihf.tar.xz  
$ export CC=`pwd`/gcc-linaro-5.3-2016.02-x86_64_arm-linux-gnueabihf/bin/arm-linux-gnueabihf- 
```

+ If you do not have the exact kernel source as the one on your target, please follow the following steps:  
     1. First find the exact version of the kernel on the host. After logging in to the host type:  

               $ ssh root@192.168.7.2  
               $ uname -r     
       
      2. After getting the exact kernel number with the revision number, download the version of kernel.For        example if your kernel's version number was 4.4.9-ti-r25, then the command would be:
        
             $ wget https://github.com/RobertCNelson/linux-stable-rcn-ee/archive/4.4.9-ti-r25.tar.gz
             $ tar xzvf 4.4.9-ti-r25.tar.gz 

    3. Copy /proc/config.gz from your BBB to your host. For this you could use scp or could copy this to a folder mounted as a remote file system using sshfs.For copying using sshfs please take a look at this link: [sshfs] (https://www.digitalocean.com/community/tutorials/how-to-use-sshfs-to-mount-remote-file-systems-over-ssh)

    4. Once config.gz is on your host, gunzip it, rename it to .config and move it to the kernel source directory:
       
               $ mv config.gz /path/to/your/kernel/source/directory
               $ cd /kernel/source/directory
               $ gunzip config.gz
               $ mv config .config
       
     5. Then cross compile the kernel source. Here -j8 allows for parallel processing to enable faster compilation. Please adjust this option to suit your host machine.  
                  $ make -j8 ARCH=arm LOCALVERSION=-ti-r25 CROSS_COMPILE=path/to/the/cross/compile/toolchain  zimage dtbs
       
+ Download the PRU code generation tools(for x86 machines). This will open up a GUI installer. Please follow instructions and install at a convenient place:  
```bash
$ wget http://downloads.ti.com/codegen/esd/cgt_public_sw/PRU/2.1.2/ti_cgt_pru_2.1.2_linux_installer_x86.bin  
$ chmod+x ti_cgt_pru_2.1.2_linux_installer_x86.sh
$ ./ti_cgt_pru_2.1.2_linux_installer_x86.sh
```     


+ Clone the repository:  
```bash
$ git clone https://github.com/chanakya-vc/PRU-I2C_SPI_master.git
```
+ Cross Compile the Driver:  
```shell
$ cd PRU-I2C_SPI_master/I2C/Driver
$ make ARCH=arm CROSS_COMPILE='/path/to/cross/compiler' -C '/path/to/kernel/source' M=$PWD
```
+ Cross Compile the firmware. The binary will appear in the gen folder.
```shell
$ cd  PRU-I2C_SPI_master/I2C/Firmware
$ export PRU_CGT=/path/to/ti-pru-code-generation-tools
$ make
```
+ Then scp/use sshfs to copy the compiled driver,firmware, along with the BB-PRU0I2C-00A0.dts file present in 
$ PRU-I2C_SPI_master/I2C/Driver to the BBB.

+ Then, in the BBB terminal, mux the pin-headers in pruin and pruout mode, with the help of the following commands:
```shell
$ config-pin P8_11 pruout
$ config-pin P8_12 pruout
$ config-pin P9_27 pruin
$ config-pin P9_30 pruin
```


+ Once the pins are muxed succesfully and  the above mentioned files are on the BBB, first compile and load the dts file:
```shell
$ sudo su root
$ dtc -O dtb -o BB-PRU0I2C-00A0.dtbo -b 0 -@ BB-PRU0I2C-00A0.dts
$ mv BB-PRU0I2C-00A0.dtbo  /lib/firmware
$ echo BB-PRU0I2C > /sys/devices/platform/bone_capemgr/slots
```

+ To load the driver,perform the following steps:
```shell
$ insmod pru0_i2c-subsystem.ko
```
+ Each registered I2C adapter gets a number, which is dynamically allocated. Please check as to what number is allocated to PRU0_I2C. Also check for platform driver entries in sys/bus/platform

+ To load the firmware binary, perform the following steps:
```shell
$ mv PRU-I2C_SPI_master.out /lib/firmware/am335x-pru0-fw
$ rmmod -f pru_rproc
$ modprobe pru_rproc
```

+ Hence now an userspace driver can access this adapter through the /dev interface. The module i2c-dev has to be loaded for this. 