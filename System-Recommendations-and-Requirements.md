In order to run the FermiBottle Docker image comfortably, the Fermi Science Support Center offers the following recommendations.

## General Recommendations

* Administrative Privileges (root). Installing and running docker containers requires administrative permissions for certain setup steps. If you do not have administrative permissions on your system you will need to contact your system administrator and get them to prepare your environment for you.
* 64-bit, 4(or more) core processor. 
* 8GB system RAM.
* 128GB of available Disk Storage space. Most analyses will not require that much storage, though it is a possibility.

## Operating System Specific Recommendations

### Linux
* Preferred distributions are CentOs, Debian, Fedora, and Ubuntu. These are the platforms explicitly supported by Docker.
* Docker support for other Linux distributions is quite good, and almost universally available through your distribution's package manager. Please refer to you distribution's specific documentation page or forum for help solving any docker setup issues.
* X11. This is the default graphical rendering system on all major distributions of Linux and the only one supported by the FermiBottle.

### MacOS
* Operating System version 10.15 (Catalina) or 11 (Big Sur)
* XQuartz X11 windowing system version 2.8.1 https://www.xquartz.org/
* Intel Macs are preferred. We have anecdotal reports that Arm64 (M1) Macs can successfully run the FermiBottle, but are not able to offer broad support for that platform at this time.
* VirtualBox prior to version 4.3.30 must not be installed as it is not compatible with Docker.
* BIOS-level hardware virtualization support must be enabled in your BIOS settings. This is enabled by default on all newer macs.

### Windows
* The only supported version is Windows 10 64-bit: (Home, Pro, Enterprise, or Education) version 1903 (Build 18362 or higher).
* WSL 2 (The Windows Subsytem for Linux 2) is a hard requirement. You must use the WSL2 Docker backend.
* BIOS-level hardware virtualization support must be enabled in your BIOS settings.

## Docker

The FermiBottle is a docker container image. In order to use the container you must be able to run docker. Docker has strict hardware and software requirements, some of which have been repeated above. Please refer to The docker documentation for your system https://docs.docker.com/engine/install for further requirements and any future changes.