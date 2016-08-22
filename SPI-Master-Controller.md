# SPI MASTER CONTROLLER
Serial Peripheral Interface or SPI is a serial communication specification used in embedded systems.  It allows communication in full duplex mode, that is,  it allows for simultaneous bi-directional transfer of  data between master and slave. SPI bus is a four wire serial bus and consists of:
* Master Out Slave in(MOSI)
* Master In Slave Out(MISO)
* Clock
* Slave Select(SS)

For more information on SPI, please visit the [wikipedia page] (https://en.wikipedia.org/wiki/Serial_Peripheral_Interface_Bus)

# Some useful links
[e-linux page for Writing device drivers] (http://elinux.org/Device_Tree_Usage)

## Features supported by the Firmware
1. All four Clock Phases and Polarity
2. Option of MSB first transfer or LSB  first transfer
3. Multibyte Transfer in one Transaction
4. Option of CS active High or active low
5. Transfer speeds of up to 7Mhz

##Firmware-Driver Interactions
![SPI-driver-interactions](https://github.com/chanakya-vc/GSOC_DRIVER_IMG/blob/master/SPI_pru3.png)

+ As explained in the diagram, the driver first writes the parameters to the shared memory in the PRU-ICSS. The fimrware continuously keeps on polling for these parameters and as soon as the cpol_cpha flag is less than 2, it reads all the parameters i.e active state of CS, MSB or LSB first transfer, values of CPOL and CPHA. Meanwhile the driver parses the tx_buffer and writes value of MOSI to the shared memory 8 bits at a time. After writing the 8 bits, it sets the MOSI flag as 1. This is being polled by the firmware and on reading one, the firmware reads the data to be sent to the slave. After the transaction is complete,  it sets the MISO flag to one and lets the driver know that the MISO data is available. The driver copies this data from the shared memory into the rx_buf and hence, passes the data to the protocol driver. 

+ The BeagleBone can be wired up to see the results of the firmware and driver without the need of a slave device(if one just wishes to see waveforms on a oscilloscope). For that the code has to be modified a bit. Currently the parameters are all user defined. So just set the parameters to a fixed value in the code and also set the value of the data you wish to see as equal to the variable mosi_value in the driver's transfer_one function. The P8_11, P8_12, P9_30 are the MOSI, clock lines, and Chip select(it would not be required to wire up the MISO). Waveforms like these could be seen on the screen:(Note here clock frequency is around 10 Mhz. This is so because MISO was disabled in  this case. One will get clock frequency lesser than this.)   
![](https://github.com/chanakya-vc/GSOC_DRIVER_IMG/blob/19ba2deadfe888cdab6173edebef339e240decdd/cpol_cpha0.png) 

  


##Future Goals
+ Multi-Slave Support: This would be done by designing a dtc and providing multiple CS pins via the num-cs parameter. A future goal would be to have the driver read nodes  from a dtc file. I was not able to write such a dtc file due to time constraints of GSOC.

+ Shift the entire data transfer mechanism to DMA. Currently it is based on ioread/iowrite which poses serious  limitations to the amount of data that can be transferred from  the driver to the firmware. The maximum data that can be written to the firmware at a given time is 64 bits(limited by iowrite64()). Additional logic has to be coded so as to parse the input buffer and then write to the firmware. For multi byte transfer in one transaction, the driver continuously polls certain memory locations for flags set up by the firmware. After the firmware has successfully bit banged 8 bits of data, the driver again parses the input buffer and sends in the next 8 bits. DMA with its own clock would be more efficient and would not consume so many processor resources. It would allow  the entire buffer to be passed to the firmware and let it parse the buffer.

+ A future goal would have configurable clock speeds. It could be done by providing appropriate delay in clock transitions depending upon parameters.

+ Currently the driver and firmware poll flags set up in the shared memory in the PRU-ICSS to know when they should read the data buffer i.e. when the data transfer is complete. A future goal would be to add interrupts so that continuous polling is not required.

+ The multibyte transfer is still subject to some improvements. Some work remains to be done on the chip-select subroutine in the firmware so that CS does not toggle from low to high to low again after every 8 bits but after the entire data transfer is complete.     

##Steps to compile the driver and Firmware and load it onto a BeagleBone Black
For compiling the driver please follow these steps:

+ Get the latest cross compiling toolchain:  
```bash
$ wget -c https://releases.linaro.org/components/toolchain/binaries/5.3-2016.02/arm-linux-gnueabihf/gcc-linaro-5.3-2016.02-x86_64_arm-linux-gnueabihf.tar.xz  
$ tar xf gcc-linaro-5.3-2016.02-x86_64_arm-linux-gnueabihf.tar.xz  
$ export CC=`pwd`/gcc-linaro-5.3-2016.02-x86_64_arm-linux-gnueabihf/bin/arm-linux-gnueabihf- 
```

+ If you do not have the exact kernel source as the one on your target, please follow the following steps:  
    1. First find the exact version of the kernel on the host. After logging in to the host type:  

          `$ ssh root@192.168.7.2`  
          `$ uname -r`     
       
    2. After getting the exact kernel number with the revision number, download the version of kernel.For        example if your kernel's version number was 4.4.9-ti-r25, then the command would be:
       ```shell
$ wget https://github.com/RobertCNelson/linux-stable-rcn-ee/archive/4.4.9-ti-r25.tar.gz
$ tar xzvf 4.4.9-ti-r25.tar.gz
       ```  
    3. Copy /proc/config.gz from your BBB to your host. For this you could use scp or could copy this to a folder mounted as a remote file system using sshfs.For copying using sshfs please take a look at this link: [sshfs] (https://www.digitalocean.com/community/tutorials/how-to-use-sshfs-to-mount-remote-file-systems-over-ssh)

    4. Once config.gz is on your host, gunzip it, rename it to .config and move it to the kernel source directory:
       ```shell
$ mv config.gz /path/to/your/kernel/source/directory
$ cd /kernel/source/directory
$ gunzip config.gz
$ mv config .config
       ```
    5. Then cross compile the kernel source. Here -j8 allows for parallel processing to enable faster compilation. Please adjust this option to suit your host machine.  

       ```shell 
$ make -j8 ARCH=arm LOCALVERSION=-ti-r25 CROSS_COMPILE=path/to/the/cross/compile/toolchain  zimage dtbs
       ``` 
+ Download the PRU code generation tools(for x86 machines). This will open up a GUI installer. Please follow instructions and install at a convenient place:  
```shell
$ wget http://downloads.ti.com/codegen/esd/cgt_public_sw/PRU/2.1.2/ti_cgt_pru_2.1.2_linux_installer_x86.bin  
$ chmod+x ti_cgt_pru_2.1.2_linux_installer_x86.sh
$ ./ti_cgt_pru_2.1.2_linux_installer_x86.sh
```     


+ Clone the repository:  
```shell
$ git clone https://github.com/chanakya-vc/PRU-I2C_SPI_master.git
```
+ Cross Compile the Driver:  
```shell
$ cd PRU-I2C_SPI_master/SPI/Driver
$ make ARCH=arm CROSS_COMPILE='/path/to/cross/compiler' -C '/path/to/kernel/source' M=$PWD
```
+ Cross Compile the firmware. The binary will appear in the gen folder.
```shell
$ cd  PRU-I2C_SPI_master/SPI/Firmware
$ export PRU_CGT=/path/to/ti-pru-code-generation-tools
$ make
```
+ Then scp/use sshfs to copy the compiled driver,firmware, along with the BB-PRU0SPI-00A0.dts file present in 
$ PRU-I2C_SPI_master/SPI/Driver to the BBB.

+ Once the above mentioned files are on the BBB, first compile and load the dts file:
```shell
$ sudo su root
$ dtc -O dtb -o BB-PRU0SPI-00A0.dtbo -b 0 -@ BB-PRU0SPI-00A0.dts
$ mv BB-PRU0SPI-00A0.dtbo  /lib/firmware
$ echo BB-PRU0SPI > /sys/devices/platform/bone_capemgr/slots
```
+ Then mux the pin-headers in pruin and pruout mode:
```shell
$ config-pin P8_11 pruout
$ config-pin P8_12 pruout
$ config-pin P9_27 pruin
$ config-pin P9_30 pruout
```
+ To load the driver,perform the following steps:
```shell
$ insmod pru0_spi-subsystem.ko
```
+ Check whether a node spidev3.0 is present in /dev

+ To load the firmware binary, perform the following steps:
```shell
$ mv PRU-I2C_SPI_master.out /lib/firmware/am335x-pru0-fw
$ rmmod -f pru_rproc
$ modprobe pru_rproc
```
+ A spidev node spidev3.0 is available to /dev. Protocol Drivers can write to this node and ask the spi-core to call to call the transfer-one function in the Controller Driver. 