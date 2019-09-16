
Error: Docker needs to run on your host and current user must be able to use it.  
Solution: Make sure current user is added to the docker group. 
```bash
chmod -aG docker $USER
```