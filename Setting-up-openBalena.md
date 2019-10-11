# Introduction
Balena provides the following [documentation](https://www.balena.io/open/docs/getting-started) to setup openBalena, creating a Balena application and deploying application to a BalenaOS device. The provided documentation expects the user to have two separate machines to run the server and Balena CLI respectively. Furthermore, the documentation is specifically to run on Ubuntu Server 18.04. This project ran both the server and CLI on the same machine using Ubuntu Desktop 18.04. Furthermore a hotspot created  The documentation is thorough however the following tips are provided for convenience. 

# Setting up openBalena on a laptop
0. ```apt-get``` has been deprecated for Ubuntu. Alternatively a user can use ```apt``` package manager.  
1. Docker needs to first be installed before installing openBalena and the current user must be added to the docker group before running. If running desktop version of Ubuntu the steps to ssh into the server and create a new user can be skipped.  
The following commands add the current user to docker group and install docker and Docker compose. 
```
usermod -aG docker $USER
sudo apt install docker.io
curl -L https://github.com/docker/compose/releases/download/1.24.0/docker-compose-Linux-x86_64 -o /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose
```
2. After docker has been installed, install the following dependencies for openBalena.
```
sudo apt install libssl-dev nodejs npm
```
2. Clone openBalena to home directory. The openBalena repo provides scripts to automate the process of setting up openBalena. 
3. The quickstart script sets up the server. If the domain parameter (-d) is left out, the domain is defaulted to openbalena.local. This project used the default domain. The email address and password is required to login into the server from the CLI.
```
./scripts/quickstart -U <email address> -P <password> -d mydomian.com
```
4. The compose script started an instance of the openBalena server on the machine. 
```
./scripts/compose up -d # Start instance
./scripts/compose down  # End instance
```
5. Domain configuration in the documentation was lacking. Edit the ```/etc/hosts``` file as shown below if the openBalena server and CLI are running on the same machine. If not, the IP addresses will change to point to the server machine.
[[images/CNAME.png]]
6. Install BalenaCLI. Installation instructions are located [here](https://github.com/balena-io/balena-cli/blob/master/INSTALL.md). I found just running the following command worked.
```
npm install balena-cli -g --production --unsafe-perm
```
7. Provided documentation expects the user to edit the ```~/.balenarc.yml``` file. Notice that this file does not exist initially and needs to be created by the user. Add the following line to the newly created file. The domain name will changed based off -d parameter in step 3.
```
balenaUrl: "openBalena.com"
```
8. Export self-signed certificates. 
Trying to login following the documentation produced an error. A forum suggested adding the first line to avoid the error. I have adjusted the path of ca.crt (line 2) from documentation as it isn't obvious where to find the file. These commands need to be re-run everytime you'd like to login into the openBalena instance.
```
export BALENARC_BALENA_URL=openbalena.com
export NODE_EXTRA_CA_CERTS=~/open-balena/config/certs/root/ca.crt
```
These commands need to be only run once.
```
export BALENARC_BALENA_URL=openbalena.com
export NODE_EXTRA_CA_CERTS=~/open-balena/config/certs/root/ca.crt
$ sudo cp ~/open-balena/config/root/ca.crt /usr/local/share/ca-certificates/ca.crt
$ sudo update-ca-certificates
$ sudo systemctl restart docker
```
