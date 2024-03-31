# Startup-SBOM

This is a simple SBOM utility which aims to provide an insider view on which packages are getting executed.

The process and objective is simple we can get a clear perspective view on the packages installed by APT (*currently working on implementing this for RPM and other package managers*). This is mainly needed to check which all packages are actually being executed.

# Installation
The packages needed are mentioned in the  `requirements.txt` file and can be installed using pip:
```bash
pip3 install -r requirements.txt
```

# Usage
- First of all install the packages.
- Secondly , you need to set up environment variables such as:
    - `Mount the image:` Currently I am still working on a mechanism to automatically define a mount point and mount different types of images and volumes but its still quite a task for me.
- Finally run the tool to list all the packages.



# Working
In order to get the package information, we use 2 methods:
- `Static Analysis`
- `Chroot Analysis`