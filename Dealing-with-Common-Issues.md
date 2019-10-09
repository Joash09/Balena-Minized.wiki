Error: Docker needs to run on your host and current user must be able to use it.  
Solution: Make sure current user is added to the docker group. 
```bash
sudo usermod -aG docker $USER
```
Logout and then log back in
***
When installing the Xilinx Design suite tools, remember to run ./install_drivers script for the SDK before proceeding to flashing the image to the Minized board.
***
The Xilinx installer installs the Design Tools under the root user. I found it helps to change the ownership of the tools to the current user. This allows the user to run the tools without needing ```sudo```. Run the following command to change ownership
```
sudo chown -R $USER <path to Xilinx tools>
```
***