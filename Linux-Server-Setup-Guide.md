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

## Adding Authentication

By default the installer only does a basic setup of MongoDB, which **doesn't include authentication**. It is highly recommended that you manually enable it so that the cluster is secure and so that you can remote access it for example with [MongoDB Compass](https://www.mongodb.com/products/compass).
Follow the instructions below to enable authentication.

1. Connect with the cluster via Mongo Shell: `mongo --port [port]`
2. Switch to the `admin` database which stores all users: `use admin`
3. Create a admin user:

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

6. Open `bot-config.json` (located in `out/` of BulletBots installation directory) and add `?authSource=admin` to the `cluster.suffix` parameter. additionally change the `cluster.url` value to `mongodb://bulletbot:[bulletbot password]@localhost:[port]`.
7. If you have the cluster running with replication enabled you will have to add a key file now. For that do the following:

        openssl rand -base64 756 > [path to key file]
        chmod 400 [path to key file]

    It's recommended that the key file is placed in BulletBots home dir and is named `mongod.key` just for consistency. You will also have to copy the key file over to the other servers and repeat the `chmod` command.

8. In the MongoDB config file (`mongod.conf` in ***[to be defined]***) add the following:

        security:
            authorization: "enabled"
            keyFile: "[path to key file]" (only add this line when replication is enabled)

    If there is already a `security` property just append the `authorization` property to it or change it to enabled. If replication is enabled you will have to change the same stuff in the other config files on the other servers.
9. Now that everything is set up you can stop BulletBot and restart the cluster (or clusters in case of replication). After the cluster is ready again just start the Bot and check its' logs. It should just look like it normally does and if not check the steps again to see if you missed something.

Note: In this guide we only add the `admin` and `bulletbot` users. If you want you can add other users to it which shouldn't effect the the bot.

# Running BulletBot

# Updating BulletBot
