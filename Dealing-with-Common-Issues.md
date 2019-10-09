Error: Docker needs to run on your host and current user must be able to use it.  
Solution: Make sure current user is added to the docker group. 
```bash
sudo usermod -aG docker $USER
```
Logout and then log back in
***
When installing the Xilinx Design suite tools, remember to run ./install_drivers script for the SDK before proceeding to flashing the image to the Minized board.
***
