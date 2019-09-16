BalenaOS for the Minized board is built using the Yocto (warrior) build system. The Yocto project relies on the concept of "layers" which allow for modularization and reuse. An explaination of each of the layers is given below. More information can be found at the [Yocto Documentation](https://www.yoctoproject.org/docs/)

```
Balena-Minized/
├── balena-yocto-scripts
├── build.sh
├── layers
│   ├── meta-balena
│   ├── meta-balena-minized
│   ├── meta-openembedded
│   ├── meta-rust
│   ├── meta-xilinx
│   │   ├── meta-xilinx-bsp
│   │   ├── meta-xilinx-contrib
│   ├── oe-meta-go
│   ├── openembedded-core
│   └── poky
├── LICENSE
├── Notes.md
└── README.md
```

* Xilinx offers hardware support for Minized from the meta-xilinx and meta-xilinx-contrib BSP layer. This layer provides the u-boot config, device tree and kernel required to boot Linux
* A list of common packages used for embedded programming is found in the meta-openembedded layer 
* Common recipes required to build BalenaOS is can be found in the meta-balena layer
* Support for BalenaOS on the Minized is offered through the meta-balena-minized layer