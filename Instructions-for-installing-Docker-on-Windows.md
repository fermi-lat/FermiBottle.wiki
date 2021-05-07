## Install WSL2
**Requirements:** Admin rights on your machine, Windows 10 (build 18362 or higher)

Docker requires Windows Subsystem for Linux 2 (WSL2) to be set up in order to use it as a virtualization backend.  While Docker also allows the use of a Hyper-V backend this is **not recommended or supported** by the FSSC.  

Follow the instructions provided by Microsoft here: [Windows Subsystem for Linux Installation Guide for Windows 10](https://docs.microsoft.com/en-us/windows/wsl/install-win10)

Make sure WSL2 is set as your default version and install either the Ubuntu or Debian distribution app via the Microsoft Store.  After installation is complete open the distro via its associated app and finish setup by providing the username/password combination you'd like to use within the linux environment.  This does not have to be the same as your Windows login.  

## Install Docker

Once WSL2 is completely set up, download and install Docker Desktop for Windows from the docker download page: [Docker Desktop](https://www.docker.com/products/docker-desktop)

After installation has been completed and you've finished all necessary reboots, open the Docker Desktop program navigate to the settings.  Click the "Resources" tab and open the "WSL Integration" settings.  Make sure the box labeled "Enable integration with my default WSL distro" is checked and that any additional distros you wish to have docker enabled in are toggled on.  Once this is done click the "Apply & Restart" button.  

You should now have access to docker within your WSL distro of choice.  Test this by opening the distro app and trying the `docker`  command in the shell.  This should print a list of command options for use with docker.  

## Installing an XWindows server and setting up forwarding
You will need an XWindows server running on your Windows 10 machine to allow the container/wsl environment to properly open GUI windows.  This has been successfully tested using the [VcXsrv Windows X Server](https://sourceforge.net/projects/vcxsrv/).  Download the software from the SourceForge link and install it.

In your Linux distro install the `openssh-server` package.  You can do this with the command `sudo apt-get install openssh-server`.  Confirm the installation and wait for it to finish.  Once that is done, set the proper display settings by running these two commands in the shell:

`export DISPLAY=$(awk '/nameserver / {print $2; exit}' /etc/resolv.conf 2>/dev/null):0`
`export LIBGL_ALWAYS_INDIRECT=1`

It is **HIGHLY RECOMMENDED** that you add these two commands to the bottom of your `~/.bash_profile` so that they are automatically run each time the distro is launched.

### Starting the Xserver
To start the Xserver in Windows 10 for the first time, run XLaunch and make the following selections on the various dialog boxes:
1. No changes on the first screen, click "Next".
2. No changes on the second screen, click "Next".
3. Select "No Access Control" on screen three. Click "Next".
4. If you want to not have to go through this each time, select "Save Configuration" and name your .xlaunch file. You can then just double click this file to start in the future.
5. Click "Finish" to start the X11 server.

## Starting the FermiBottle Docker container
This will depend slightly on the version of Docker you are using.  Follow the instructions below noting any specific variations for the appropriate version you have installed.

### Start Docker (if it's not already running)
* **Docker for Windows**: Click on the "Docker for Windows" entry in the start menu.
* **Docker Toolkit**:  Nothing needed here.  Docker will be started when you launch the terminal in the next step.

### Open a command shell
* **Docker for Windows**: You can open either a PowerShell or command prompt window.
* **Docker Toolkit**:  In this version you need to use the shell window provided by Docker that has been pre-configured to work properly.  Click on the "Docker Quickstart Terminal" entry under the Docker menu in the start menu (or the desktop icon if you had that created).

### Gather a couple more pieces of information
We're almost there.  You just need a little bit more information. For the docker container to connect to the Xserver, it needs to know your computer's IP address.  Then we'll set a variable to hold that information.  We also need to decide where we're going to store the data we're working with on the local drive and set up that path.

#### XServer data
On the command line (in the Powershell, command prompt, or Docker Terminal):
1. Run `ipconfig` and find the IP address for your primary network connection.  Note this down somewhere.
2. Select an existing directory to store your data and note the path (e.g. d:/data/FERMI)
3. Run `set-variable -name DISPLAY -value <ip address>:0.0`

#### Getting the data path
Pick a directory on your computer where you would like to have the data you are working with stored.  The docker container is designed to share this directory with the host operating system.  You can pick any directory you like on your Windows computer but it will located at /data in the container making it easy to access.  If you are using *Docker Toolkit*, you will need to pick (or create) a directory that is under the C:/Users/\<your username\> directory or the container will not be able to properly access it.

We need to note down the path to this directory for use when launching the container.  The format will depend on the version of docker you are using.
* **Docker for Windows**:  This is uses the simple Windows path directly. For example, if you have a directory on your C: drive called "FermiDocker" that you want to store data in, the path would simply be C:/FermiDocker.  
* **Docker Toolkit**:  This uses a slightly modified version of the path.  If you were using the same FermiDocker directory as above the path would be written out as //c/FermiDocker instead.

We strongly recommend you have a path with no spaces in it for simplicity.  However if you do have spaces in your path, it should would just fine since the path will be enclosed with single quotes when you use it in the command to launch the container.

Note down the path in whichever format is needed for your version of Docker.  We'll be using it in the next step.


### Starting the Docker container itself
Okay.  Now we're ready to go.  You start the docker container by running:
```
docker run --init -it -e DISPLAY=$DISPLAY -v '<path to data>:/data' -p 8888:8888 fssc/fermibottle
```
where *\<path to data\>* is simply the path you selected in the previous step.  *Note: If the selected directory isn't set up for sharing, Docker will ask if you want to share it.  Select 'Share' and then enter your password at the prompt.  You need to be an administrator in order to do this.*

You are now ready to start your analysis.

This should start up the docker container with a command prompt and be ready to go.  If this is your first time running the container, it will need to download it (about 3 GB of data) so it may take a few minutes to get started depending on your network connection.  Be patient and it provides updates as it goes.

#### Create a Bigger VM
If you get an error saying "no space left on device", this means that for some reason, the VM created by Docker Toolkit (Windows Home only) is not quite big enough to download and extract the FermiBottle image so we need to make a slightly larger one.  Run the following two commands in the Docker Quickstart Terminal:
```
docker-machine rm default
docker-machine create -d virtualbox --virtualbox-disk-size "20000" default
```
This will make a new default VM that has a 20GB disk.  You only have to do this once as Docker will use this VM each time you launch in the future.  You are now ready to actually start the container


## Using the Contianer

https://github.com/fermi-lat/FermiBottle/wiki/Using-the-Fermibottle-container