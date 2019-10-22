# Quick Note/What Is This

This setup guide will instruct and explain to you the process in which BulletBot is set up on a Linux based distribution. A good portion of this setup will be taken care of by the master installer, which will automate the installation of the prerequisites. The other portion will require manual set up.

# Tested Operating Systems

Here is a list of operating systems that BulletBot has been tested on:

* Ubuntu:
  * 16.04
  * 18.04

# Compatible Operating Systems

* Ubuntu:
  * 16.04
  * 18.04

# Getting Started

To start the setup process, execute the master installer with `sudo bash linux-master-installer.sh`. If you haven't already downloaded BulletBot, choose option `1` in the installer menu.

* Download the master installer with `cd ~/ && wget -N https://raw.githubusercontent.com/StrangeRanger/Bull/master/linux-master-installer.sh`. ***(change url later)***

## Running The Master Installer For The First Time

When running the master installer for the first time, it will create a system user called `bulletbot`, that will be used run BulletBot (see [In-Depth-Explanations](In-Depth-Explanations) for more info). Any code for BulletBot will then be moved into `/home/bulletbot`.

* **IMPORTANT**: All code for BulletBot must be placed and remain in `/home/bulletbot`. All files and folders should not be renamed or moved.

# Setting Up And Installing Prerequisites Using The Master Installer

Close to 90% of the setup process is taken care of by the master installer (`linux-master-installer.sh`). It will automatically detect whether or not the prerequisites are installed, and if it detects that some or all are not installed, you'll be prompt a menu that looks like the one below:

![Installer Menu Prerequisites](media/Installer-Menu-Prerequisites.png)

The menu will tell you whether or not a particular prerequisite is installed. To install a missing/uninstalled prerequisite, you will enter the number corresponding to that option. 

Below you will find information on what each option (excluding options 1 and 6) does and any additional and/or important information associated with the option in question. 

### 2. Install MongoDB

Option 2 will install, enable, and start MongoDB. It is important to know that it does **NOT** set up the minimum data required for BulletBot to work (MongoDB settings document). To finish setting up MongoDB and add the settings document to the database, you will want to go to [Adding Minimal Required Data to Run BulletBot](#adding-minimal-required-data-to-run-bulletbot).

### 3. Install NodeJS (will also perform the actions of option 4)

Option 3 will install NodeJS, Node, and npm. As you might have seen in the description of this option, it will also install the required packages and dependencies, which is usually handled by option 4.

### 4. Install required packages and dependencies

Option 4 will install the required packages and dependencies in a folder called `node_modules` in `/home/bulletbot`. Because option 3 already does this, you’ll most likely not need to use this option, though it is there just in case something happens to the packages and dependencies.

### 5. Set up BulletBot config file 

Option 5 will require you to input various things such as Bot Key, MongoDBurl, etc., that are used to configure BulletBot. First and foremost, if you haven't already [created your bot](Creating-A-Discord-Bot-And-Inviting-It-To-Your-Server#creating-a-discord-application--bot) and [invited it to your discord server](Creating-A-Discord-Bot-And-Inviting-It-To-Your-Server#inviting-the-bot-to-your-discord-server), do so now.

* The items you are prompted are only the most basic things. If you'd like to add/create/set up a bug forum, feature suggestions, or webhook, you will have to go into the config file and manually add/set that up yourself.
* For help with the MongoDB URL and MongoDB Suffix section (the second and third inputs), refer to https://docs.mongodb.com/manual/reference/connection-string/

#### Setting Up BulletBot's Config File With MongoDB Authentication Enabled

Before continuing, if you want to [add authentication](#adding-authentication) to MongoDB (which is highly recommended), do this now **BEFORE** setting up BulletBot’s configuration file.

If you decided to enable authentication, there are two key/important things that you will need to do when setting up the config file:

* In the second field requiring the "MongoDB URL", you will want to enter something that looks like this: `mongodb://bulletbot:[bulletbot MongoDB password]@localhost:[port]`. Note that you can add more to this, but that is the bare minimum for what the URL should look like.
  * Replace `[bulletbot MongoDB password]` with the password you gave to the MongoDB bulletbot user (the one set up [here](#adding-authentication)).
  * Replace `[port]` with the port that MongoDB/mongod.service is using (default port is `27017`). 
* In the third field requiring the "MongoDB Suffix", you will want to enter something that looks like this: `?authSource=admin`. Just like in the second field, you can add more to this, but this is the bare minimum for what the suffix should look like.


# Setting Up MongoDB

At this point, MongoDB should already be installed, running, and enabled. This is the other 10% that requires manual set up. Due to how MongoDB is set up and due to how people might want to set up MongoDB differently, this section of the setup process must be done manually. The instructions below provide the instructions to add the minimum required data to run BulletBot and set up MongoDB Authentication (optional).

## Adding The Minimal Required Data to Run BulletBot

BulletBot needs a settings document in the database to work. The difference between the `bot-config.json` and this document is that the settings in here can be changed while the bot is running and doesn't require a restart.

1. Open mongo shell: `mongo --port [port]` (default port is `27017`)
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

By default, the installer only does a basic set up of MongoDB, which **doesn't include authentication**. It is highly recommended that you manually enable it so that the cluster is secure and so that you can remote access it for example with [MongoDB Compass](https://www.mongodb.com/products/compass).

Note: Before adding authentication, it is recommended to first [add the settings document to the MongoDB database](#adding-the-minimal-required-data-to-run-bulletbot). If this isn't done first, it would make things a little bit more difficult.

Follow the instructions below to enable authentication.

1. Connect with the cluster via Mongo Shell: `mongo --port [port]` (default port is 27017)
2. Switch to the `admin` database which stores all users: `use admin`
3. Create an admin user:

   ```js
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
   ```

4. Create a user for BulletBot:

   ```js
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
   ```

5. Check if both users were added with `db.getUsers()`. The output should look like this:

   ```js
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
   ```

6. If you have the cluster running with replication enabled you will have to add a key file now. For that do the following:

   ```shell
   openssl rand -base64 756 > [path to key file]
   chmod 400 [path to key file]
   ```

    It's recommended that the key file is placed in the same dir as the `mongod.conf` file (default at `/etc/mongod.conf`) and is named `mongod.key` just for consistency. You will also have to copy the key file over to the other servers and repeat the `chmod` command. If MongoDB can't access the file, likely, he isn't the owner of it. You can change that by doing `chown mongodb:root [path to key file]`.

7. In the MongoDB config file (`mongod.conf` at `/etc/mongod.conf`) add the following:

   ```yaml
   security:
       authorization: "enabled"
       keyFile: "[path to key file]" (only add this line when replication is enabled)
   ```

    If there is already a `security` property just append the `authorization` property to it or change it to enabled. If replication is enabled you will have to change the same stuff in the other config files on the other servers.
8. Now that everything is set up you can stop BulletBot and restart the cluster (or clusters in case of replication). After the cluster is ready again just start the Bot and check its logs. It should just look like it normally does and if not check the steps again to see if you missed something.
9. Restart mongod.service `sudo systemctl restart mongod`
10. If you haven't already set up the [BulletBot config file](#), then do that and restart mongod.service like in step 9.

Note: In this guide, we only add the `admin` and `bulletbot` users. If you want you can add other users to it which shouldn't affect the bot.

# Running BulletBot

BulletBot can be ran in two different modes:

1. Run BulletBot in the background
  * This run mode runs BulletBot in the background. Though if the system is rebooted, BulletBot will not (re)start.
2. Run BulletBot in the background with auto-restart
  * This run mode runs BulletBot in the background. Though unlike the first run mode, if the system is rebooted, BulletBot will automatically restart. This process takes up to a minute from system reboot.

# Updating BulletBot

Updating BulletBot can be done using the master installer. Execute the master installer (`sudo bash /home/bulletbot/linux-master-installer.sh`) and choose option `1`.