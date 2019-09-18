After Bitbake has run the following files are produced in the ```project-root/build/tmp/deploy/images/minized-zynq7``` folder. 

1. core-image-minimal-minized-zynq7.tar.gz (root file system)
2. modules-minized-zynq7.gz (addtional modules defined in local.conf)
3. uEnv.txt
4. uImage
5. devicetree/minized-zynq7.dts (devicetree) 

These files will be stored on the eMMC of the device on two partitions. (See partitioning wiki page) The root file system and modules are extracted to mmcblk1p2 and the 

A ```u-boot``` image is also produced. This will be used to generate BOOT.bin image using the Petalinux bootgen command. The BOOT.bin contains 3 files namely, the zynq_fsbl.elf, bitstream and u-boot (generated from bitbake). 



