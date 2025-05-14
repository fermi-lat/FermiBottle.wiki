Docker containers run as separate computation environments within a host system.

The host system is responsible for giving the docker container computation resources to run. As the user you have some control over this allocation. By allocating resources to docker you are preventing other programs on your host machine from using them. Increase the docker resource allocation only if necessary.

## Linux

By default, Docker can use all the resources available on the machine. See the instructions under [Resources](https://docs.docker.com/desktop/settings/linux/#resources) to limit resources available to Docker.

## MacOS 

If you are using **Docker Desktop**:

 1. Launch the Docker desktop application by going to **Finder** > **Applications** > **Docker** or click on the whale icon in the menu bar at the top of the screen and select **Preferences**.
 1. Click **Resources** in the side menu.
 1. Adjust the available number of CPUs, the amount of available Memory, or the available hard drive space.
 1. Click **Apply and Restart**.

See [Docker Settings for Mac](https://docs.docker.com/desktop/settings/mac/), particularly the instructions under [Resources](https://docs.docker.com/desktop/settings/mac/), for more details and other options. 

If you are using **Colima**, follow the [Customizing the VM](https://github.com/abiosoft/colima?tab=readme-ov-file#customizing-the-vm) instructions. 

## Windows

Similarly to Linux, Docker can use all the resources available to WSL2 Virtual Machine (VM), which by default can be limited (e.g., the amount of memory WSL2 can use).  To modify the defaults, you will need to change the [WSL configuration options](https://docs.microsoft.com/en-us/windows/wsl/wsl-config#configure-global-options-with-wslconfig).

See [Docker Settings for Windows](https://docs.docker.com/desktop/settings/windows/), particularly the instructions under [Resources](https://docs.docker.com/desktop/settings/windows/#resources), for more details and other options.  Note that some instructions only apply if you are running Docker in Hyper-V mode (which we don't recommend).