# Quick Note
The setup process can either be done via a script (`linux-master-installer.sh`) or manually. This setup guide will include instructions for what you want to do for both for ~~the manual setup and~~ automatic setup. Though whether you decide to set everything up manually or automatically via the installer script, please download `linux-master-installer.sh`, as it is the easiest way to download and update the bot, and makes sure that everything is installed and setup properly before allowing you to run the bot.

# Operating Systems

Currently, the only tested operating system is Ubuntu 18.04. In the future, more will be tested and this page will be updated.

# Compatible Operating Systems

* Ubuntu: 18.04

# Getting started

To start the setup process, execute `linux-master-installer.sh`. If you haven't already downloaded BulletBot, choose option `1` in the installer menu.

* The master installer has to be executed with sudo, due to many of the options requiring sudo, such as when it is trying to install MongoDB onto the system.
* Download the master installer with `cd ~/ && wget -N <location of raw linux-master-installer.sh>`.

## Running "linux-master-installer.sh" for the first time

When running the master installer for the first time, it will create a system user called `bulletbot` that will be used run BulletBot (see the [white paper](../White-Paper) for more info). A home directory for BulletBot will be created as well. Any code for BulletBot on the system will then be moved into `/home/bulletbot`.

* **IMPORTANT**: All code for BulletBot must be placed and remain in `/home/bulletbot`. All files and folders should stay where they are, not moved around, or their names changed.

# Setting Up And Install Prerequisites Using The Master Installer

Close to 90% of the setup process can be taken care of with the master installer (`linux-master-installer.sh`). The master installer will automatically detect whether or not the prerequisites are installed or not, and if it detects that some or all are not installed, you'll be prompt a menu that looks like the one below:

<img alt="Installer Menu Prerequisites" src="https://github.com/Jet132/BulletBot/blob/autosetup-start-and-more/media/Installer-Menu-Prerequisites.png">

The menu will tell whether or not a particular prerequisite is installed. To install the the missing/uninstalled prerequisite, you will enter the number corresponding to that option. 

Below you will find information on what each option (excluding options 1 and 6) does and any additional and/or important information associated with the option in question. 

### 2. Install MongoDB

Option 2 will install, enable, and start MongoDB. Though it is important to know that it does not set up the minimum data required for BulletBot to properly use MongoDB and work. In order to finish setting up the minimum requirements for MongoDB, you will want to go to [Setting mongodb up](#Adding Minimal Required Data to Run BulletBot).

### 3. Install NodeJS (will also perform the actions of option 4)

Option 3 will install NodeJS, Node and npm. As you might have seen in the description of the option, it will also install the required packages and dependencies.

### 4. Install required packages and dependencies

Option 4 will install the required packages and dependencies in a folder called `node_modules` in `/home/bulletbot`. Because option 3 already does this, this option will most likely not be used by you, though it is there as a just in case something happens to the packages and dependencies.

### 5. Setup BulletBot config file

If you haven't already setup your bot and invited it to your server.............. 

Option 5 will require you to input varies things that are used to configure BulletBot (i.e. bot key, mongodb url, googleapikey).....
.........
.......

refer to here (https://docs.mongodb.com/manual/reference/connection-string/) for help on mongodb url and mongodb suffix


* Before continuing with this option, take a look and see whether or not you want to [add authorization](#Adding Authentication) to MongoDB. If you decide you want to add it, wait to configure the bot config file until you have done that. If not, you can set up the config file now. if you use this, you will want to use the suffix `?authSource=admin`
* The items you are prompted are only the basic things. If you'd like to add and/or create a bug forum, etc., you will have to go into the config file and manually add/set that up.
* There will be a few items that are required and a few that are not. If the specific input does not say that it can be left blank, it is a required field.

# Setting Up MongoDB

If MongoDB is not already installed on the system, it will show up on the same menu as all the other prerequisites. Unlike all the other ones in the prerequisites, this option will only install MongoDB. Due to how MongoDB is set up and due to how people may want to set up MongoDB, the setup process will have to be done manually. The instructions below provide a general setup method/how it was done for the original BulletBot that is being hosted by Bark Ranger.

## Adding Minimal Required Data to Run BulletBot

refer to the read me.....

## Adding Authentication

By default, the installer only does a basic setup of MongoDB, which **doesn't include authentication**. It is highly recommended that you manually enable it so that the cluster is secure and so that you can remote access it for example with [MongoDB Compass](https://www.mongodb.com/products/compass).
Follow the instructions below to enable authentication.

1. Setup the port you want in /etc/mongo.conf
2. Connect with the cluster via Mongo Shell: `mongo --port [port]`
3. Switch to the `admin` database which stores all users: `use admin`
4. Create an admin user:

        db.createUser(
            {
                user: "admin",
                pwd: "[your password]",
                roles: [
                                    {
                                            "role" : "userAdminAnyDatabase",
                                            "db" : "admin"
                                    },
                                    {
                                            "role" : "readWriteAnyDatabase",
                                            "db" : "admin"
                                    },
                                    {
                                            "role" : "clusterAdmin",
                                            "db" : "admin"
                                    }
                            ]
            }
        )
5. Create a user for BulletBot:

        db.createUser(
            {
                user: "bulletbot",
                pwd: "[bulletbot password]",
                roles: [
                                    {
                                            "role" : "readWrite",
                                            "db" : "main"
                                    },
                                    {
                                            "role" : "readWrite",
                                            "db" : "webhooks"
                                    },
                                    {
                                            "role" : "readWrite",
                                            "db" : "mStats"
                                    },
                                    {
                                            "role" : "read",
                                            "db" : "settings"
                                    }
                            ]
            }
        )
6. Check if both users were added with `db.getUsers()`. The output should look like this:

        [
                {
                        "_id" : "admin.admin",
                        "userId" : UUID("[some id]"),
                        "user" : "admin",
                        "db" : "admin",
                        "roles" : [
                                {
                                        "role" : "userAdminAnyDatabase",
                                        "db" : "admin"
                                },
                                {
                                        "role" : "readWriteAnyDatabase",
                                        "db" : "admin"
                                },
                                {
                                        "role" : "clusterAdmin",
                                        "db" : "admin"
                                }
                        ],
                        "mechanisms" : [
                                "SCRAM-SHA-1",
                                "SCRAM-SHA-256"
                        ]
                },
                {
                        "_id" : "admin.bulletbot",
                        "userId" : UUID("[some id]"),
                        "user" : "bulletbot",
                        "db" : "admin",
                        "roles" : [
                                {
                                        "role" : "readWrite",
                                        "db" : "main"
                                },
                                {
                                        "role" : "readWrite",
                                        "db" : "webhooks"
                                },
                                {
                                        "role" : "readWrite",
                                        "db" : "mStats"
                                },
                                {
                                        "role" : "read",
                                        "db" : "settings"
                                }
                        ],
                        "mechanisms" : [
                                "SCRAM-SHA-1",
                                "SCRAM-SHA-256"
                        ]
                }
        ]

7. If you have the cluster running with replication enabled you will have to add a key file now. For that do the following:

        openssl rand -base64 756 > [path to key file]
        chmod 400 [path to key file]

    It's recommended that the key file is placed in the same dir as the `mongod.conf` file (default at `/etc/mongod.conf`) and is named `mongod.key` just for consistency. You will also have to copy the key file over to the other servers and repeat the `chmod` command. If MongoDB can't access the file it is very likely that he isn't the owner of it. You can change that by doing `chown mongodb:root [path to key file]`.

8. In the MongoDB config file (`mongod.conf` at `/etc/mongod.conf`) add the following:

        security:
            authorization: "enabled"
            keyFile: "[path to key file]" (only add this line when replication is enabled)

    If there is already a `security` property just append the `authorization` property to it or change it to enabled. If replication is enabled you will have to change the same stuff in the other config files on the other servers.
9. Now that everything is set up you can stop BulletBot and restart the cluster (or clusters in case of replication). After the cluster is ready again just start the Bot and check its logs. It should just look like it normally does and if not check the steps again to see if you missed something.
10. Go to ***((wiki link leading to bot configuration part))*** and learn how to set up the bot configuration file... add `?authSource=admin` to the `cluster.suffix` parameter. Additionally, change the `cluster.url` value to `mongodb://bulletbot:[bulletbot password]@localhost:[port]`. *OR* Finish setting up MongoDB, then go here to learn to setup `bot-config.json` using the
11. restart mongod.service `sudo systemctl restart mongod`

Note: In this guide, we only add the `admin` and `bulletbot` users. If you want you can add other users to it which shouldn't affect the bot.

# Running BulletBot

# Updating BulletBot
