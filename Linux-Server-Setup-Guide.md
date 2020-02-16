# What Is This
This setup guide will instruct and explain to you the process in which BulletBot is set up on a Linux based distribution. The majority of the setup is taken care of by the installer(s), which will automate the installation of the prerequisites. That said, there is a small portion that requires manual set up.

If you are doing dev work on BulletBot or just want to set BulletBot up manually, please follow the [Linux Dev Setup Guide](https://github.com/CodeBullet-Community/BulletBot/wiki/Linux-Dev-Setup-Guide).

## Important Note Before Continuing
As a note, some of the contents of this setup guide are only applicable to BulletBot [v1.2.8](https://github.com/CodeBullet-Community/BulletBot/releases/tag/v1.2.8) and later. Due to improper writing/handling of past documentation, there is no proper documentation that can be referred to for versions older than v1.2.8.

# Officially Supported Linux Distributions
Below is a list of Linux Distributions that BulletBot is officially supported on. It also lists what versions of MongoDB and Node.js, along with other system specifications that are supported on a specific distribution (version):

| Distro        | MongoDB Support        | Node\.js Support | Architecture |
|---------------|------------------------|------------------|--------------|
| Ubuntu 16\.04 | 3\.4, 3\.6, 4\.0, 4\.2 | 8\.x\-13\.x      | 64 bit<br>- \(ARM64 not supported\) |
| Ubuntu 18\.04 | 4\.0, 4\.2             | 8\.x\-13\.x      | 64 bit       |
| Debian 9      | 4\.0, 4\.2             | 8\.x\-13\.x      | 64 bit       |
| Debian 10     | 4\.2\.1\+              | 8\.x\-13\.x      | 64 bit       |
| RHEL 7        | 3\.4, 3\.6, 4\.0, 4\.2 | 8\.x\-13\.x      | 64 bit       |
| RHEL 8        | 4\.2\.1\+              | 8\.x\-13\.x      | 64 bit       |
| CentOS 7      | 3\.4, 3\.6, 4\.0, 4\.2 | 8\.x\-13\.x      | 64 bit       |
| CentOS 8      | 4\.2\.1\+              | 8\.x\-13\.x      | 64 bit       |

For more infomration on supported platforms specific to MongoDB and Node.js, visit:
* MongoDB: https://docs.mongodb.com/manual/installation/#supported-platforms
* Node.js: https://github.com/nodesource/distributions/blob/master/README.md

## Versions of MongoDB and Node.js Installed
These are the versions of MongoDB and Node.js that are installed via the installers:
* MongoDB: Version 4.2.x
* Node.js: Version 13.x

# Getting Started (EDIT/REWORD)
To start the setup process, download the master installer with: `cd ~/ && wget -N https://github.com/CodeBullet-Community/BulletBot/releases/latest/download/linux-master-installer.sh && sudo chmod +x linux-master-installer.sh`

Execute the master installer using `sudo bash linux-master-installer.sh`, then download BulletBot by choose option `1` in the installer menu.

* If you know what you are doing and rather download a specific release (such as a pre-release), download the master installer using: `cd ~/ && wget -N https://github.com/CodeBullet-Community/BulletBot/releases/download/[tag]/linux-master-installer.sh && sudo chmod +x linux-master-installer.sh`
  * Replace `[tag]` with the tag/version number of the release you want to download the master installer from
  * Please note that if you use this method, you might not get the results that you are expecting, as the master installer and sub-master installers will usually grab files from the most recent release. Though more often than not, the pre-releases will grab items from its own release.

## Running the Master Installer for the First Time
When running the master installer for the first time, a system user called `bulletbot` will be created (see [In-Depth-Explanations](In-Depth-Explanations) for more info). Any and all code used by/for BulletBot will then be moved into `/home/bulletbot`.

![System User Creation](media/Creating-System-User.png)

# Setting Up and Installing Prerequisites Using the Master Installer (EDIT/REWORD A LITTLE)
The (master) installer(s) automatically detect whether or not the prerequisites have installed and/or set up. If it detects that some or all have not been installed/set up, you'll be prompt a menu that looks similar to the one below:

![Installer Menu Prerequisites](media/Installer-Menu-Prerequisites.png)

The menu will indicate whether or not a particular prerequisite is installed/set up. To install a missing/uninstalled prerequisite, you will enter the number corresponding to that option.

Below, you will find information on what each option (excluding options 1 and 6) does, and any additional and/or important information associated with the option in question.

## 2. Install MongoDB
Option 2 installs, enables, and start MongoDB.

It is important to know that it does **NOT** set up the [MongoDB settings document](#adding-the-settings-document-to-the-database). The settings document can be added to the database after all the other prerequisites have been installed/set up, but must be taken care of before you run BulletBot. 

## 3. Install Node.js (will also perform the actions of option 4)
Option 3 installs Node.js, node, and npm.

As you might have read in the description of this option, it will also install the required packages and dependencies that would otherwise be installed via option 4.

## 4. Install required packages and dependencies
Option 4 installs the required packages and dependencies in a folder called `node_modules` in `/home/bulletbot`.

Because option 3 already takes care of this, it is unlikely that you'll need to use this option, but is provided as a failsafe, for if the packages and dependencies go mission.

## 5. Set up BulletBot config file
Option 5 requires you to enter information such as the bot key, MongoDB URL, etc.. This information will be placed into BulletBot's configuration file (`bot-config.json`).

First and foremost, if you haven't already [created an application/bot](Creating-&-Inviting-A-Bot#creating-a-discord-application--bot), do so now. You’ll need the bot key that is generated when you create your bot.

* If you would like to use webhooks, you will have to manually edit `bot-config.json`. On the line containing `"URL": "[ip address or domain name]"`, replace `[ip address or domain name]` with your system’s public IP Address or domain name. Please note that if your public IP Address is not static, it will not be possible to use webhooks.
* For help with the MongoDB URL and MongoDB Suffix field (the second and third fields), refer to <https://docs.mongodb.com/manual/reference/connection-string/.>

### Setting Up BulletBot's Config File with MongoDB Authentication Enabled
If you want to use [authentication](#adding-authentication) in combination with MongoDB (which is highly recommended), there are two fields in the configuration process that will require special attention.

* In the second field requiring the "MongoDB URL", you will at the minimum need to enter: `mongodb://bulletbot:[bulletbot MongoDB password]@localhost:[port]`. Note that more can be added to the URL, but what is shown is the bare minimum for what the URL can be.
  * Replace `[bulletbot MongoDB password]` with a password that you'll be giving the bulletbot user when setting up [MongoDB Authentication](#adding-authentication)).
  * Replace `[port]` with the port number that MongoDB/mongod.service will be using (default port is `27017`).
    * Please note that if you are using a firewall, you'll need to allow the port that mongod.service will use.
* In the third field requiring the "MongoDB Suffix", you will at the minimum need to enter: `?authSource=admin`. Just like in the second field, more can be added to the URL, but what is shown is the bare minimum for what the Suffix can be.

* Refer to <https://docs.mongodb.com/manual/reference/connection-string/> for help

# Setting Up MongoDB
At this point, MongoDB should already be installed, enabled, and running. Below are the instructions on how to add the MongoDB settings document (required) and set up MongoDB Authentication (optional).

## Adding the Settings Document to the Database (EDIT/REWORD A LITTLE)
BulletBot needs a settings document placed in the database to work. The settings document is similar to `bot-config.json`, but whereas the JSON file requires BulletBot to be a restart for any changes to be applied, changes to the settings document take immediate effect without requiring BulletBot to be restarted.

Before adding the document, make sure to add your Discord user ID to the `botMasters` field in the document. The ID should be a long string of numbers that are similar to `1234567890`.

1. Open mongo shell: `mongo --port [port]` (default port is `27017`)
2. Switch to the `settings` collection: `use settings`
3. Insert the following document:
    ```json
    db.settings.insert(
    {
        "prefix": "?!",
        "presence":{
            "status":"online",
            "game":{
                "name":"something...",
                "type":"WATCHING"
            }
        },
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
    )
    ```

* You can set the presence of BulletBot by editing these settings in the document:

    ```json
    "presence":{
        "status":"online",
        "game":{
            "name":"?!help",
            "type":"PLAYING"
        }
    },
    ```

## Adding Authentication (EDIT/REWORD A LITTLE)
By default, the installer only does a basic set up of MongoDB, which **doesn't include authentication**. It is highly recommended that you manually enable it so that the cluster is secure and so that you can remotely access it, for example, with [MongoDB Compass](https://www.mongodb.com/products/compass).
* For info on how to use/setup MongoDB Compass, go here Accessing-the-Database-via-MongoDB-Compass

Follow the instructions below to enable authentication. Make sure to replace `[admin password]` with a password you'll remember, and `[bulletbot password]` with the password you used when setting up BulletBot's config file.
1. Connect with the cluster via the Mongo Shell: `mongo --port [port]` (default port is `27017`)
2. Switch to the `admin` database which stores all users: `use admin`
3. Create an admin user:

   ```js
   db.createUser(
   {
       user: "admin",
       pwd: "[admin password]",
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

6. If you have the cluster running with [replication](https://docs.mongodb.com/manual/replication/) enabled, you will have to add a key file. To do this, do the following:

   ```bash
   openssl rand -base64 756 > [path to key file]
   chmod 400 [path to key file]
   chown mongodb:root [path to key file]
   ```

    It's recommended that the key file is placed in the same dir as the `mongod.conf` file (default at `/etc/mongod.conf`) and is named `mongod.key`, just for consistency. You will also have to copy the key file over to the other servers and repeat the `chmod` and `chown` command.

7. In the MongoDB config file (`mongod.conf` at `/etc/mongod.conf`) add the following:

   ```yaml
   security:
       authorization: "enabled"
       keyFile: "[path to key file]" # (only add this line when replication is enabled)
   ```

    If there is already a `security` property just append the `authorization` property to it or change it to enabled. If replication is enabled you will have to change the same stuff in the other config files on the other servers.

8. Now that everything is set up, you can restart the cluster by executing `sudo systemctl restart mongod`.

9. You are now set to start BulletBot in a run mode

Note: In this guide, we only add the `admin` and `bulletbot` users. If you want you can add other users to it which shouldn't affect the bot.

# Running BulletBot (EDIT/REWORD...)
You can find more detailed info here (LINK TO IN DEPTH WIKI)

![Run Modes 1](media/Run-Modes-1.png)
![Run Modes 2](media/Run-Modes-2.png)

## Run Modes

BulletBot can be run in two different modes:

* Run BulletBot in the background
  * This mode runs BulletBot in the background of the system. If the system is rebooted, BulletBot will not (re)start.
* Run BulletBot in the background with auto-restart
  * This mode runs BulletBot in the background of the system. Though unlike the first run mode, if the system is rebooted, BulletBot will automatically start. This process takes up to a minute from the system reboot.

## Checking BulletBot Run Status

When the master installer is displaying the BulletBot run options, it will also indicate whether a specific run mode is "Setup to use" or is "Running" in that mode (refer to the images above).

When it displays:

* ![Run Status 1](media/Running-Status-1.png)
  * The required files to run BulletBot in [run mode], are set up and ready to go.
* ![Run Status 2](media/Running-Status-2.png)
  * BulletBot is currently running in [run mode].

Note: When a run mode displays "Running in this mode", you can choose that option to restart BulletBot in that same mode.

# Updating BulletBot

Updating BulletBot can be done via the master installer, using the same option that downloads BulletBot.

1. Execute the master installer (`sudo bash /home/bulletbot/linux-master-installer.sh`)
2. Choose option `1` in the installer menu
3. Follow the instructions displayed on your screen
