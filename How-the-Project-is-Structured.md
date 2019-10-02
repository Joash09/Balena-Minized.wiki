The file structure of repo is as follows.
```
Balena-Minized
├── balena-yocto-scripts
├── build.sh
├── layers
├── LICENSE
├── Notes.md
└── README.md
```
All necessary layers (except ```layers/meta-balena-minized```) to build the relevant image are included as submodules in the ```layers/``` directory. All layers are checked out to the warrior branch. It is discouraged to make changes to these included submodules.

Configurations samples and recipes specific to this project are located in the ```layers/meta-balena-minized``` layer. Configurations to build for Minized is located in the ```layers/meta-balena-minized/conf``` folder and recipes are found under their relevant ```layers/meta-balena-minized/recipes-*``` folders. 