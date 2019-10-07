# Information
The following pipeline for flashing an image to the Minized board was adapted by Dan Collins. (found [here](https://www.collinsnz.com/booting-yocto-on-the-avnet-minized.html))

After Bitbake has run the following files are produced in the ```<project-root>/build/tmp/deploy/images/minized-zynq7``` folder. 

1. core-image-minimal-minized-zynq7.tar.gz (root file system)
2. modules-minized-zynq7.gz (additional modules defined in local.conf)
3. uEnv.txt
4. uImage
5. devicetree/minized-zynq7.dts (devicetree) 
6. u-boot.elf

These files will be stored on the eMMC of the device on two partitions. (See partitioning wiki page) 

Files can be added to the eMMC Copy the uEnv.txt file, minized-zynq7.dts and uImage onto the mmcblk1p1 partition of the eMMC. The root file system and modules need to be extracted to mmcblk1p2. Unfortunately, the mmcblk1p2 partition needs to be formatted to ext4 which can't be done using the provided petalinux image. 

The root file system and additional modules should be extracted to the mmcblkp2 partition of the eMMC. 

A ```u-boot``` image is also produced. This will be used to generate BOOT.bin image using the Petalinux bootgen command. The BOOT.bin contains 3 files namely, the zynq_fsbl.elf, bitstream and u-boot (generated from bitbake). Xilinx SDK provides a graphical interface instead. Process is illustrated below.  

# Creating BOOT.BIN
Clicking on the Xilinx option on the navigation pane then clicking Create Boot Image, the following screen is presented. Select the BIF path (path to boot image which can be anywhere). The output path will change as well. Next click add on the right of the window. Select fsbl.elf (from FSBL project), bitstream (hardware wrapper project) and u-boot.elf (from output of Yocto build). The order of in which they are added is important.
[[images/CreateBootImage.png]]

# Flashing Image to Minized
After bootgen has run. Plug in the Minized board the build machine. Select the Xilinx option on the navigation pane and select Program flash. The following window will appear. Add the path to Image file and FSBL file. The Image file is found at the output path identified above and the FSBL is found in the FSBL project. (Same fsbl.elf file added to the BOOT.BIN in the previous step). 
[[images/ProgammingFlash.png]]
