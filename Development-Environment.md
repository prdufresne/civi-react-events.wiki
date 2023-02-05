If you plan to contribute to the development of this plugin, you're going to need a number of tools in your development environment. the following instructions are based in using AlmaLinux version 8.6 as your operating system. If you're running on a different operating system, you may choose to use a virtual machine to build your development environment.

## Required Steps

1. Install git on your VM: `sudo dnf -y install git` (this may have been done during VM installation)
1. Switch the node.js module stream to 16: `sudo dnf module enable nodejs:16`
1. Install nodejs 16: `sudo dnf module -y install nodejs:16`
1. Create a folder to house your development files. `sudo mkdir /var/development`
1. Make your user the owner of the development folder `chown user:user /var/development`
1. Change directories to the folder you just created. `cd /var/development`
1. Clone this repository.

## Optional Steps

1. Disable SELinux (This is optional, but SELinux can create some unexpected errors)
    1. Set your VM to permissive mode `sudo setenforce 0`
    1. Modify the SELinux config file `sudo vi /etc/selinux/config`
        1. Modify the SELinux type: `SELINUXTYPE=disabled`
1. Install Visual Studio Code
    1. Import the Microsoft GPG key: `sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc`
    1. Create a repo file `sudo vi /etc/yum.repos.d/vscode.repo`
    1. Add the following lines below to the new file
    1. Execute `sudo dnf -y install code`

```
[code]
name=Visual Studio Code
baseurl=https://packages.microsoft.com/yumrepos/vscode
enabled=1
gpgcheck=1
gpgkey=https://packages.microsoft.com/keys/microsoft.asc
```

