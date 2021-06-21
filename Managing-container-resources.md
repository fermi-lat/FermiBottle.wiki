Docker containers run as separate computation environments within a host system.
The host system is responsible for giving the docker container computation resources to run. As the user you have some control over this allocation. By allocating resources to docker you are preventing other programs on your host machine from using them. Increase the docker resource allocation only if necessary.

## Linux

## MacOS 

 1. Launch the Docker desktop application by going to Finder > Applications > Docker.
 1. Click "Resources" in the right, hand menu.
 1. Adjust the available number of CPUs, the amount of available Memory, or the available hard drive space.
 1. Click "Apply and Restart".

## Windows