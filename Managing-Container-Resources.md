Docker containers run as separate computation environments within a host system.

The host system is responsible for giving the docker container computation resources to run. As the user you have some control over this allocation. By allocating resources to docker you are preventing other programs on your host machine from using them. Increase the docker resource allocation only if necessary.

## Linux

By default, Docker can use all the resources available on the machine. 

## MacOS 

 1. Launch the Docker desktop application by going to Finder > Applications > Docker.
 1. Click "Resources" in the right, hand menu.
 1. Adjust the available number of CPUs, the amount of available Memory, or the available hard drive space.
 1. Click "Apply and Restart".

See [Docker for Mac Manual](https://docs.docker.com/docker-for-mac/), particularly the instructions under [Resources](https://docs.docker.com/docker-for-mac/#resources), for more details and other options. 

## Windows

On Windows the resources are managed by the host system, so you will need to follow the instructions for modifying those using the [WSL configuration options](https://docs.microsoft.com/en-us/windows/wsl/wsl-config#configure-global-options-with-wslconfig).

See [Docker for Windows Manual](https://docs.docker.com/docker-for-windows/), particularly the instructions under [Resources](https://docs.docker.com/docker-for-windows/#resources), for more details and other options. 