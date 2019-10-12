# Quick Note/What Is This

This setup guide will instruct and explain to you, the process in which BulletBot is set up on a Linux based distribution. 

# Operating Systems

Currently, the only tested operating system is Ubuntu 18.04. In the future, BulletBot will be tested on other operating systems and distributions of Linux, to which this page will then be updated.

# Compatible Operating Systems

* Ubuntu: 18.04

# Getting Started

To start the setup process, execute the master installer with `sudo bash linux-master-installer.sh`. If you haven't already downloaded BulletBot, choose option `1` in the installer menu.

* Download the master installer with `cd ~/ && wget -N <location of raw linux-master-installer.sh>`. ***(for now it's location is: https://raw.githubusercontent.com/StrangeRanger/Bull/master/linux-master-installer.sh)***

## Running "linux-master-installer.sh" For The First Time

When running the master installer for the first time, it will first create a system user called `bulletbot` that will be used run BulletBot (see ***[NAME OF WIKI PAGE](LINK???)*** for more info). Any code used for BulletBot will then be moved into `/home/bulletbot`.

* **IMPORTANT**: All code for BulletBot must be placed and remain in `/home/bulletbot`. All files and folders should not be renamed or moved.
* The only time that any code existing outside of `/home/bulletbot` is if `/home/bulletbot` or the bulletbot system user doesn't already exist. If one or both already exists, and you have downloaded the code outside of bulletbot's home directory, you will have to manually move it in there.

# Setting Up And Install Prerequisites Using The Master Installer

Close to 90% of the setup process is taken care of by the master installer (`linux-master-installer.sh`). It will automatically detect whether or not the prerequisites are installed, and if it detects that some or all are not installed, you'll be prompt a menu that looks like the one below:

<img alt="Installer Menu Prerequisites" src="https://github.com/Jet132/BulletBot/blob/autosetup-start-and-more/media/Installer-Menu-Prerequisites.png">

***Change the URL and image in the future***

The menu will tell you whether or not a particular prerequisite is installed. To install the missing/uninstalled prerequisite, you will enter the number corresponding to that option. 

Below you will find information on what each option (excluding options 1 and 6) does and any additional and/or important information associated with the option in question. 

### 2. Install MongoDB

Option 2 will install, enable, and start MongoDB. It is important to know that it does **NOT** set up the minimum data required for BulletBot to properly use MongoDB and work. Without it, it will be impossible to communicate from discord to BulletBot. To finish setting up the minimum requirements for MongoDB, you will want to go to [Adding Minimal Required Data to Run BulletBot](#adding-minimal-required-data-to-run-bulletBot).

### 3. Install NodeJS (will also perform the actions of option 4)

Option 3 will install NodeJS, Node, and npm. As you might have seen in the description of this option, it will also install the required packages and dependencies, which is usually handled by option 4.

### 4. Install required packages and dependencies

Option 4 will install the required packages and dependencies in a folder called `node_modules` in `/home/bulletbot`. Because option 3 already does this, this option will most likely not be used by you, though it is there as a just in case something happens to the packages and dependencies.

### 5. Setup BulletBot config file 

Option 5 will require you to input various things such as Bot Key, MongoDBurl, etc., that are used to configure BulletBot. First and foremost, if you haven't already ***[created your bot](URL)*** and ***[invited it to your discord server](URL)***, do so now.

Before continuing and/or setting up the config file, take a look and see whether or not you want to [add authorization](#adding-authentication) to MongoDB. If you decide you want to add it, wait to configure the bot config file, [add the minimal required data to run bulletBot](#adding-minimal-required-data-to-run-bulletbot), then [add authorization](#adding-authentication) to MongoDB. There are two things that you will need to do if you want to set this up. When you set up the bot config file, for the second input (MongoDB URL) you will want to add something that looks like this (must look something like this at a minimum): `mongodb://bulletbot:[bulletbot MongoDB password]@["localhost" / IP address / domain name]:[port]` (default port is `27017`). In the third input (MongoDB Suffix) the minimum thing you need to have is: `?authSource=admin`. If you don't want to set this up, go ahead and set up the config file then go to [Adding Minimal Required Data to Run BulletBot](#adding-minimal-required-data-to-run-bulletbot) and skip [add authorization](#adding-authentication) to MongoDB.

* For help with the MongoDB URL and MongoDB Suffix section (the second and third inputs), refer to https://docs.mongodb.com/manual/reference/connection-string/
* The items you are prompted are only the most basic things. If you'd like to add/create/set up a bug forum, feature suggestions, or webhook, you will have to go into the config file and manually add/set that up yourself.
* There will be a few items that are required and a few that are not. If the input does not say that it is required, it can be left blank.

# Setting Up MongoDB

At this point, MongoDB should already be on the system, running and enabled. This is the other ~10% of the setup that requires manual setup. Due to how MongoDB is set up and due to how people might want to set up MongoDB differently, this section of the setup process must be done manually. The instructions below provide the instructions to add the minimum required data to run BulletBot and set up MongoDB Authentication (optional).

## Adding Minimal Required Data to Run BulletBot

BulletBot needs a settings document in the database to work. The difference between the `bot-config.json` and this document is that the settings in here can be changed while the bot is running and doesn't require a restart.

1. Open mongo shell: `mongo --port [port]`
2. Switch to the `settings` collection: `use settings`
3. Insert the following document: `db.settings.insert([document])`

    ```json
    {
        "prefix": "?!",
        "embedColors": {
            "default": 8311585,
            "help": 8311585,
            "neutral": 4868682,
            "negative": 15805477,
            "warn": 16086051,
            "positive": 8311585
        },
        "botMasters": ["[user ID of bot masters]"],
        "commands": {
            "animal": {
                "apis": {
                    "cat": "https://some-random-api.ml/img/cat",
                    "dog": "https://some-random-api.ml/img/dog",
                    "fox": "https://some-random-api.ml/img/fox",
                    "panda": "https://some-random-api.ml/img/panda",
                    "red-panda": "https://some-random-api.ml/img/red_panda",
                    "bird": "https://some-random-api.ml/img/birb",
                    "pikachu": "https://some-random-api.ml/pikachuimg"
                }
            },
            "purge": {
                "maxMessages": 1000
            }
        }
    }
    ```

## Adding Authentication

By default, the installer only does a basic setup of MongoDB, which **doesn't include authentication**. It is highly recommended that you manually enable it so that the cluster is secure and so that you can remote access it for example with [MongoDB Compass](https://www.mongodb.com/products/compass).

Follow the instructions below to enable authentication.

1. Connect with the cluster via Mongo Shell: `mongo --port [port]` (default port is 27017)
2. Switch to the `admin` database which stores all users: `use admin`
3. Create an admin user:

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
4. Create a user for BulletBot:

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
5. Check if both users were added with `db.getUsers()`. The output should look like this:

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

6. If you have the cluster running with replication enabled you will have to add a key file now. For that do the following:

        openssl rand -base64 756 > [path to key file]
        chmod 400 [path to key file]

    It's recommended that the key file is placed in the same dir as the `mongod.conf` file (default at `/etc/mongod.conf`) and is named `mongod.key` just for consistency. You will also have to copy the key file over to the other servers and repeat the `chmod` command. If MongoDB can't access the file, likely, he isn't the owner of it. You can change that by doing `chown mongodb:root [path to key file]`.

7. In the MongoDB config file (`mongod.conf` at `/etc/mongod.conf`) add the following:

        security:
            authorization: "enabled"
            keyFile: "[path to key file]" (only add this line when replication is enabled)

    If there is already a `security` property just append the `authorization` property to it or change it to enabled. If replication is enabled you will have to change the same stuff in the other config files on the other servers.
8. Now that everything is set up you can stop BulletBot and restart the cluster (or clusters in case of replication). After the cluster is ready again just start the Bot and check its logs. It should just look like it normally does and if not check the steps again to see if you missed something.
9. Restart mongod.service `sudo systemctl restart mongod`
10. If you haven't already set up the [BulletBot config file](#), then do that and restart mongod.service like in step 9.

Note: In this guide, we only add the `admin` and `bulletbot` users. If you want you can add other users to it which shouldn't affect the bot.

# Running BulletBot

# Updating BulletBot
