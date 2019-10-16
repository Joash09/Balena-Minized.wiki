After cloning the repository run the following commands to set up the directory for building.
````
submodule init
submodule update
```

A script has been invluded to automate the build process and can be invoked as follows.

```
chmod +x build.sh
. ./build.sh
```

After waiting a while, the produced files are located in ```build/tmp/deploy/images/minized-zynq7```
