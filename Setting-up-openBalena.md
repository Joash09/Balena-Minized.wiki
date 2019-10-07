# Introduction
Balena provides the following [documentation](https://www.balena.io/open/docs/getting-started) to setup openBalena, creating a Balena application and deploying application to a BalenaOS device. The documentation is thorough however the following tips are provided for convenience. 

# Setting up openBalena on a laptop
0. ```apt-get``` has been deprecated for Ubuntu. Alternatively a user can use ```apt``` package manager.  
1. Docker needs to first be installed before installing openBalena and the current user must be added to the docker group before running. This can be done by running the following command and restarting the computer.
```
usermod -aG docker balena
```
2. After docker has been installed, clone openBalena to home directory. The openBalena repo provides scripts to automate the process of setting up openBalena. 
3. Domain configuration documentation was lacking. 

