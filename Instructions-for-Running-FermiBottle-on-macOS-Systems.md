## Installing Docker

FermiBottle requires Docker, which is available for macOS systems. The Docker Community Edition (CE) installer is an open source program provided for the docker community.
[Docker provides installation instructions here](https://docs.docker.com/docker-for-mac/install/#install-and-run-docker-for-mac)

## Acquire the FermiBottle Image

The FermiBottle image is an approximately 3 GB file that is hosted on [Docker Hub](https://hub.docker.com/r/fssc/fermibottle). You can download it using a Docker pull command:

`docker pull fssc/fermibottle`

## Prepare your shared directory

The shared directory is a folder on your host machine whose contents are also visible inside the container. Our default instructions are going to ensure that everyone is working from the same shared directory in the same location, but if you are clever you can point this anywhere else on your machine.

```bash
mkdir $HOME/shared
```

## Create a container from the FermiBottle image

1. This requires XQuartz to be installed and the _"Allow Connections from Network Clients"_ option to be selected in XQuartz > Preferences > Security. This is accessed from the drop down menu in the upper left corner of your screen, next to the Apple logo.
1. **Quit XQuartz after setting this option.**
1. Open your activity monitor, make sure XQuartz is shut down.
1. Open XQuartz again and shut it down again for good measure. This time use `CMD-Q`.
1. If you're still not sure whether XQuartz shut down all the way, maybe reboot.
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