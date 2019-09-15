# Operating Systems

Currently the only tested operating systems is Ubuntu 18.04. In the future, more will be tested and this page will be updated.

# Compatible Operating Systems

* Ubuntu: 18.04

# Getting started

To start the setup process, execute `linux-master-installer.sh`. If you haven't already downloaded BulletBot, choose option `1` in the installer menu.

* If it's your first time running `linux-master-installer.sh`, it is recommended to execute the script using `sudo`, due to several of the options require root privileged, such as installing MongoDB.
* Download the master installer with `cd ~/ && wget -N <location of raw linux-master-installer.sh>`.

## Running `linux-master-installer.sh` for the first time

When running the master installer for the first time, it will create a system user called `bulletbot` that is used run BulletBot (see the white paper for more info https://github.com/Jet132/BulletBot/wiki/White-Paper). A home directory for bulletbot will be created as well. Any code for BulletBot on the system will then be moved into /home/bulletbot. 

# Prerequisites

All prerequisites can be installed via the `linux-master-installer.sh`. The master installer will automatically detect whether or not the prerequisite is installed or not. If if detects that there are some prerequisites that are not installed, you'll be prompt a menu that looks like the one below _**(((insert an image of what it should look like)))**_. 

## npm and nodejs


## Packages installed with npm


## bot-config.json


# Downloading and Setting Up MongoDB

If MongoDB is not already installed on the system, it will show up in the same menu as all the other prerequisites. Unlike all the other ones in the prerequisites, this option will only install MongoDB. Do to the how MongoDB is set up and due to how people may want to set up MongoDB, the setup process will have to be done manually. The instructions below provide a general setup method/how it was done for the original BulletBot that is being hosted by Bark Ranger. 


# Running BulletBot


# Updating BulletBot