# Installing Docker Engine

The [Docker Desktop](https://docs.docker.com/desktop/) offers a user-friendly GUI interface, making it probably the easiest way to install the [Docker Engine](https://docs.docker.com/engine/) and manage containers like the FermiBottle on macOS. However, Docker now requires many companies and government entities to purchase a license to use the Desktop software. It remains free for personal and educational purposes. We have included instructions for both installing the engine using Docker Desktop and an alternative method for installing and managing the Docker Engine using [Homebrew](https://brew.sh) and [Colima](https://github.com/abiosoft/colima). You may also want to use Colima if you preferred a command line interface rather than a GUI.

Note the licensing only applies to the Desktop management software. The Docker Engine is still free to use. 

## Install Docker Desktop 

If you wish to use the Docker Desktop, you should make sure that you are able to do so under the [licensing terms](https://docs.docker.com/subscription/desktop-license/).  If not, use the Homebrew/Colima instructions in the next section. 

To install Docker Desktop follow the instructions given here:  [https://docs.docker.com/desktop/setup/install/mac-install/#install-and-run-docker-for-mac](https://docs.docker.com/desktop/setup/install/mac-install/#install-and-run-docker-for-mac).  


## Install Homebrew and Podman/Desktop (Runs the Likelihood notebooks faster than Colima)

If you do not want or cannot use Docker Desktop, you can install an alternative that uses the same commands as the Docker Engine.
1. Install [Homebrew](https://brew.sh/), if not already installed. Instructions can be found here:  
   https://smallsharpsoftwaretools.com/tutorials/homebrew/
2. Install Podman using brew:   
   brew install --cask podman-desktop
3. Start Podman-Desktop using Mac’s Finder. Double click on name to load it.
4. Once the GUI has started,  keep the defaults (There are 3),  
   click on “Start onboarding”
5. The next few screens/popups will state items are missing, and will ask you to install them. Your password is also required.
6. Continue until you get to:   Create a Podman machine. 
7. At the “Create a Podman machine”, my defaults were set to:  
    * 6 cpus (out of 12). 
    * 4 GB of memory (which I increased to 12 Gb/ out of 24Gb). 
    * Kept the default of 100 GB hard drive space.   
    Click on  “Next”  
9. To stop/shutdown Podman, close the Podman Desktop.  
10. When you see "docker start/attach/stop", please use "podman" instead:  
    "podman start/attach/stop"
 
## Install Homebrew and Colima

If you do not want or cannot use Docker Desktop, you can install the Docker Engine with Homebrew and Colima. 

 1. Install [Homebrew](https://brew.sh), if not already installed. Instructions can be found here: [https://smallsharpsoftwaretools.com/tutorials/homebrew/](https://smallsharpsoftwaretools.com/tutorials/homebrew/).  
 2. Install Colima via Homebrew: [https://smallsharpsoftwaretools.com/tutorials/use-colima-to-run-docker-containers-on-macos](https://smallsharpsoftwaretools.com/tutorials/use-colima-to-run-docker-containers-on-macos). 
 3. Colima defaults to only using 2 GiB of memory, which is probably too low and can cause problems. You can change this with an option to the start command.  
      [https://github.com/abiosoft/colima?tab=readme-ov-file#customizing-the-vm](https://github.com/abiosoft/colima?tab=readme-ov-file#customizing-the-vm).  

    The Colima command line options for increasing the number of cpus and memory assigned to it:  
    colima start --cpu 4 --memory 8  

    Start Colima with as many processors/memory you feel comfortable dedicating to it. 

You will need to do run the start command after restarting or rebooting your Mac.  After Colima is started, standard Docker commands will work, e.g., `docker images`

You can stop Colima with `colima stop `.

## Acquire the FermiBottle Image

The FermiBottle image is a compressed file (around 3.5 GB) that is hosted on [Docker Hub](https://hub.docker.com/r/fssc/fermibottle). You can download it using a Docker pull command:

`docker pull fssc/fermibottle`

For local storage, the image expands to 9.17GB.

## Create your shared directory

The shared directory is a folder on your host machine whose contents are also visible inside the container. Our default instructions are to put it in your home directory, but, if you are want, you can point this to anywhere else on your machine.

```bash
mkdir $HOME/shared
```

## Create a container from the FermiBottle image

1. This requires XQuartz to be installed and the _"Allow Connections from Network Clients"_ option to be selected in XQuartz > Preferences > Security. This is accessed from the drop down menu in the upper left corner of your screen, next to the Apple logo.
1. You may need to restart XQuartz to ensure this option takes effect.
1. Create a new FermiBottle container by copying this block of code into your command line and running it:

```bash

When using Docker Desktop or Colima:  
xhost + 127.0.0.1 && \
docker create -it --init \
-e HOST_USER_ID=`id -u $USER` \
-e DISPLAY=host.docker.internal:0 \
-v "$HOME/shared":/shared \
-p 8888:8888 \
fssc/fermibottle

If using  Podman , please use this command instead (WITHOUT the HOST_USER_ID line):  
xhost + 127.0.0.1 && \
podman create -it --init \
-e DISPLAY=host.containers.internal:0 \
-v "$HOME/shared":/shared \
-p 8888:8888 \
fssc/fermibottle

```

The big string of numbers and letters that gets printed out is your _Container ID_. That can be hard to remember so you may instead want to use the _NAME_. These should both be listed for you if you run `docker/podman ps -a`.

If you were successful, we recommend you *Do Not* make duplicate containers by running docker create again. It can be frustrating if you lose track of which one all of your work was done in if it wasn't saved to the shared directory.

Continue to [Using the FermiBottle container.](https://github.com/fermi-lat/FermiBottle/wiki/Using-the-Fermibottle-container)