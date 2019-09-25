## Linux with only Xilinx BSP build (thud branch)
* Upon boot device tree was not found. Solution was to embed the device tree in u-boot (Solution by Dan Collins)
* Kernel panic. Try using updated branches

## Linux with only Xilinx BSP build (warrior branch)
* Build error "u-boot/1_2019.01-r0/build/u-boot.elf': No such file or directory"
* Upon inspection, a patch for *-zynq7 boards in meta-xilinx-bsp is said to have resolved the issue for boards supported by this layer. I copied the patch to work for meta-xilinx-contrib layer which supports the Minized board  
Add line: UBOOT_ELF_zynq = "u-boot"
* Needed to fix GPIO clk. Error of "no input clock found" for GPIO pins. Added patch as suggested by Dan Collins (still not working)

## Kernel Issues
* Despite trying various patches and using updated branches, the kernel panic error still persisted. It was then assumed it might be caused due the rootfs not being found. This is probably because eMMC isn't formatted correctly.
* Need to format the eMMC before usage,
* Before moving uEnv.txt over to Minized change /dev/mmcblk0p2 to /dev/mmcblk1p2
* Tried using bitstream provided by Avnet...still not working.

## Balena tutorial file rename
* According to tutorial, files balena-image.bbappend and balena-image-flasher.bbappend needed to be added to recipes-core/images folder. Upon inspection the meta-balena-common did not contain recipes of the same name to append to. Therefore, I had to replace "balena" with "resin" in the file names to match files found in provided layer.
* Similarly I had to change names for recipes-support files
* It was often the case for missing recipes that I had to find a layer that was missing and include it.

## Balena Layer includes
* The local.conf.sample must include BALENA_STORAGE_minized-zynq7 = "overlay2" to prevent compilation error
* Needed to set busybox PTEST_BINDIR = "0" in a .bbappend file to prevent compilation error. (File already existed) 