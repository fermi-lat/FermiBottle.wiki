## Installing Docker Engine


Initially the  [Docker Desktop](https://docs.docker.com/desktop/) was our preferred method for installing the Docker Engine to run the FermiBottle image.
At that time, the Desktop was free to use by everybody, but ownership changed the licensing terms.
Which now requires  a [subscription](https://docker.p2hp.com/pricing/index.html) for big companies to continue to use it.
 Even though the Desktop is a commercial product now, the Docker Engine is still free to use.
The plan is to continue with the Docker Engine (for as long as it stays free.)
So, this page has been updated to include a free alternative installation instructions for the Docker Engine using [Colima](https://github.com/abiosoft/colima).

To install the Docker Engine, please use one of these approaches:  
  1. Installation of the Docker Desktop for the Mac can be found here:   
[https://docs.docker.com/desktop/setup/install/mac-install/#install-and-run-docker-for-mac](https://docs.docker.com/desktop/setup/install/mac-install/#install-and-run-docker-for-mac).  
  2. Installing the Docker Engine using Homebrew/[Colima](https://github.com/abiosoft/colima/tree/main):  
    1. Install [Homebrew](https://brew.sh), if not already installed. Instructions can be found here:  
           [https://smallsharpsoftwaretools.com/tutorials/homebrew/](https://smallsharpsoftwaretools.com/tutorials/homebrew/).  
    2. Install Colima via Homebrew:  
           [https://smallsharpsoftwaretools.com/tutorials/use-colima-to-run-docker-containers-on-macos](https://smallsharpsoftwaretools.com/tutorials/use-colima-to-run-docker-containers-on-macos)  
           * Colima needs to be started/stopped using:  
               colima start/stop   
    So, this is a new step needed when restarting/rebooting the Mac.  
    After Colima is started, standard Docker commands work as previously expected:  
               docker images

## Acquire the FermiBottle Image

The FermiBottle image compressed is a 3.56 GB file that is hosted on [Docker Hub](https://hub.docker.com/r/fssc/fermibottle). You can download it using a Docker pull command:

`docker pull fssc/fermibottle`
Local storage, the image expands to 9.17GB.

## Prepare your shared directory

The shared directory is a folder on your host machine whose contents are also visible inside the container. Our default instructions are going to ensure that everyone is working from the same shared directory in the same location, but if you are clever you can point this anywhere else on your machine.

```bash
mkdir $HOME/shared
```

## Create a container from the FermiBottle image

1. This requires XQuartz to be installed and the _"Allow Connections from Network Clients"_ option to be selected in XQuartz > Preferences > Security. This is accessed from the drop down menu in the upper left corner of your screen, next to the Apple logo.
1. You may need to restart XQuartz to ensure this option takes effect.
1. Create a new FermiBottle container by copying this block of code into your command line and running it:

```bash
xhost + 127.0.0.1 && \
docker create -it --init \
-e HOST_USER_ID=`id -u $USER` \
-e DISPLAY=host.docker.internal:0 \
-v "$HOME/shared":/shared \
-p 8888:8888 \
fssc/fermibottle
```

The big string of numbers and letters that gets printed out is your _Container ID_. That can be hard to remember so you may instead want to use the _NAME_. These should both be listed for you if you run `docker ps -a`.

If you were successful, we recommend you *Do Not* make duplicate containers by running docker create again. It can be frustrating if you lose track of which one all of your work was done in if it wasn't saved to the shared directory.

Continue to [Using the FermiBottle container.](https://github.com/fermi-lat/FermiBottle/wiki/Using-the-Fermibottle-container)