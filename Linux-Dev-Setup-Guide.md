# BulletBot Development Setup

This guide will help you manually set up BulletBot on a Linux based distribution, allowing you to code and test new features for BulletBot. It will also show you how to compile the code which, if you want to have a dev release, can be helpful. Once you have set up your dev environment, you will then be able to start coding.

# Officially Supported Linux Distributions
Below is a list of Linux Distributions that BulletBot is officially supported on. It also lists what versions of MongoDB and Node.js, along with other system specifications that are supported on that supported distribution (version):
* Ubuntu:
  * 16.04
    * MongoDB 3.4, 3.6, 4.0, 4.2
      * Not compatible with ARM64 processor
    * Node.js 8.x-13.x
    * 64 bit architecture
  * 18.04
    * MongoDB 4.0, 4.2
    * Node.js 8.x-13.x
    * 64 bit architecture
* Debian:
  * 9
    * MongoDB 3.6.5+, 4.0, 4.2
    * Node.js 8.x-13.x
    * 64 bit architecture
  * 10
    * MongoDB 4.2.1+
    * Node.js 8.x-13.x
    * 64 bit architecture
* RHEL:
  * 7
    * MongoDB 3.4, 3.6, 4.0, 4.2
    * Node.js 8.x-13.x
    * 64 bit architecture
  * 8
    * MongoDB 4.2.1+
    * Node.js 8.x-13.x
    * 64 bit architecture
* CentOS:
  * 7
    * MongoDB 3.4, 3.6, 4.0, 4.2
    * Node.js 8.x-13.x
    * 64 bit architecture
  * 8
    * MongoDB 4.2.1+
    * Node.js 8.x-13.x
    * 64 bit architecture

# Gettings Started

## 1. Installing MongoDB And Node.js

First, you will have to install the required software to compile and run the bot. BulletBot runs on Node.js and uses a MongoDB cluster to work. Download and install both via the links below:

* Node.js
  * Download and install via a package manager: https://nodejs.org/en/download/package-manager/
* MongoDB:
  * Download and install guide: https://docs.mongodb.com/manual/administration/install-on-linux/
  * Note: Do not start mongod.service, after MongoDB has been installed

It is recommended to install [MongoDB Compass](https://docs.mongodb.com/compass/master/install/) alongside MongoDB, as it can make connecting to the database easier.

## 2. Install Node.js Global Packages

Now that Node.js is installed, you will also have to install TypeScript to be able to compile `.ts` files to `.js` files. Additionally, if you want you can download TypeDoc to build the source documentation. Execute the following commands in a terminal to:

* install [TypeScript](https://www.npmjs.com/package/typescript): `sudo npm install -g typescript`
* install [TypeDoc](https://www.npmjs.com/package/typedoc) (optional): `sudo npm install -g typedoc`

## 3. Setting Up Project Directory

After everything is installed, it's time to start adding the necessary files and folders.

### 3.1. Folder Structure

A recommended folder structure in your project folder would be the following:

```
.
├── database (location of MongoDB cluster)
├── BulletBot (repo location)
└── docs (location of docs build by TypeDoc)
```

Note:
* The rest of this guide will assume you are using this folder structure.
* You are not expected to create these folders right now. The guide will tell you when you will need to create them. (The BulletBot directory is created when the repo is cloned)

### 3.2. Cloning The Repo

Clone the repo into your project directory by executing:

```
git clone https://github.com/CodeBullet-Community/BulletBot.git
```

If you rather clone a specific branch in the repository, execute:

```
git clone -b [branch name] --single-branch https://github.com/CodeBullet-Community/BulletBot.git
```

* Replace `[branch name]` with the name of the branch you want to clone.

## 4. Installing Node.js Local Packages

Now that the BulletBot repo has been downloaded, you'll need to install the rest of the Node.js packages locally. Inside the BulletBot repo directory, execute:

```
npm install
```

## 5. Setting Up The MongoDB Cluster

In this guide, the cluster is set up without any authentication or replication. For people who are running BulletBot on a public discord server and/or outside of the development environment, it is highly recommended to add authentication.

### 5.1. Starting The Cluster

Create the database directory in your project folder and in a new terminal (window), start the MongoDB cluster using

```
mongod --port [port] --dbpath [absolute path to database dir]
```

Note:

* Default port 27017
* This command only start mongod.service in the current session. This means that you will have to do this every time before you try to run BulletBot.
* If mongod.service has already been started, this command will not work. Stop the service by executing `sudo systemctl stop mongod.service`.
* If it can't find the command, you will have to manually add it to PATH. The cluster is ready when it prints out `[initandlisten]` waiting for connections (might not be the last line it prints out). Don't kill the process as this would kill the cluster.

### 5.2. Inserting Settings Document

BulletBot needs a settings document placed in the database to work. When you add the document, make sure to add your Discord user ID to the `botMasters` field. The ID should be a long string of numbers that look similar to `1234567890`. 

Note: The difference between the `bot-config.json` and this document, is that the settings in here can be changed while BulletBot is running and doesn't require a restart.

1. Open mongo shell: `mongo --port [port]` (default port 27017)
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

## 6. Adding Bot Config File

In addition to the settings document, as mentioned above, a `bot-config.json` file needs to be created. UwU will want to put following template into `BulletBot/out/bot-config.json` (if the code is already compiled) or `BulletBot/src/bot-config.json` (if the code has not been compiled):

```json
{
    "version": "v[version number]",
    "botToken": "[bot token]",
    "cluster": {
        "url": "mongodb://localhost:[port]",
        "suffix": ""
    },
    "googleAPIKey": "[optional Google API key]",
    "bugForm": {
        "url": "[url to google form]",
        "serverID": 123,
        "serverName": 123,
        "userID": 123,
        "userName": 123,
        "messageID": 123,
        "channelID": 123,
        "bug": 123
    },
    "suggestionForm": {
        "url": "[url to google from]",
        "serverID": 123,
        "serverName": 123,
        "userID": 123,
        "userName": 123,
        "messageID": 123,
        "channelID": 123,
        "suggestion": 123
    },
    "globalUpdateInterval": 10000,
    "cleanInterval": 600000,
    "pActionsInterval": 1000,
    "YTResubInterval": 259200000,
    "crashProof": {
        "file": "../crashProof.time",
        "interval": 10000
    },
    "callback": {
        "URL": "[ip address or domain name]",
        "port": 8000,
        "path": "/webhooks"
    },
    "youtube": {
        "logo": "https://www.android-user.de/wp-content/uploads/2018/07/icon-youtobe.png",
        "color": 16711680,
        "name": "YouTube"
    }
}
```

If you haven't already [created a discord bot](Creating-&-Inviting-A-Bot#creating-a-discord-application--bot), you'll need to do that before creating `bot-config.json`. (You need to do this to get the bot key for the config file)

Note:

- The Google API key is only required if you want to use commands that require access to Google services
- The callback is only required when you want to use webhooks
- `bugForm` and `suggestionForm` are only required when you want to log bugs and suggestions and are google forms.

## 7. Compile Code & Running BulletBot

### 7.1. Compile TypeScript Code

Before running BulletBot, you first need to compile the TypeScript code into JavaScript code. To do this, open a new terminal (window), then execute `tsc` in the `BulletBot` directory. This will start the compiler in watch mode, which means it will automatically compile changes in the TypeScript code.

### 7.2. Running BulletBot

After all the code has compiled into JavaScript, you can now run BulletBot in your current session by executing `node out/index.js` in the `BulletBot` directory. You'll see information printed to the screen, displaying logs on BulletBot's startup. The logs should look similar to this:

```
[24/10/2019 01:16:15.109] [INFO]   [commands.js:null:52]     loading 4 commands in out/commands/
[24/10/2019 01:16:15.111] [INFO]   [commands.js:null:55]     1: help.js loaded!
[24/10/2019 01:16:15.113] [INFO]   [commands.js:null:55]     2: info.js loaded!
[24/10/2019 01:16:15.115] [INFO]   [commands.js:null:55]     3: ping.js loaded!
[24/10/2019 01:16:15.116] [INFO]   [commands.js:null:55]     4: status.js loaded!
[24/10/2019 01:16:15.117] [INFO]   [filters.js:null:54]      loading 1 filters in out/filters/
[24/10/2019 01:16:15.118] [INFO]   [filters.js:null:57]      1: kappa.js loaded!
[24/10/2019 01:16:15.119] [INFO]   [commands.js:null:52]     loading 2 commands in out/commands/Fun/
[24/10/2019 01:16:15.122] [INFO]   [commands.js:null:55]     1: abc.js loaded!
[24/10/2019 01:16:15.125] [INFO]   [commands.js:null:55]     2: animal.js loaded!
[24/10/2019 01:16:15.126] [INFO]   [commands.js:null:52]     loading 9 commands in out/commands/Management/
[24/10/2019 01:16:15.127] [INFO]   [commands.js:null:55]     1: admin.js loaded!
[24/10/2019 01:16:15.128] [INFO]   [commands.js:null:55]     2: commands.js loaded!
[24/10/2019 01:16:15.130] [INFO]   [commands.js:null:55]     3: filters.js loaded!
[24/10/2019 01:16:15.131] [INFO]   [commands.js:null:55]     4: immune.js loaded!
[24/10/2019 01:16:15.132] [INFO]   [commands.js:null:55]     5: log.js loaded!
[24/10/2019 01:16:15.133] [INFO]   [commands.js:null:55]     6: megalog.js loaded!
[24/10/2019 01:16:15.135] [INFO]   [commands.js:null:55]     7: mod.js loaded!
[24/10/2019 01:16:15.136] [INFO]   [commands.js:null:55]     8: prefix.js loaded!
[24/10/2019 01:16:15.144] [INFO]   [commands.js:null:55]     9: youtube.js loaded!
[24/10/2019 01:16:15.144] [INFO]   [commands.js:null:52]     loading 7 commands in out/commands/Misc/
[24/10/2019 01:16:15.146] [INFO]   [commands.js:null:55]     1: botsuggest.js loaded!
[24/10/2019 01:16:15.147] [INFO]   [commands.js:null:55]     2: bug.js loaded!
[24/10/2019 01:16:15.148] [INFO]   [commands.js:null:55]     3: channelinfo.js loaded!
[24/10/2019 01:16:15.153] [INFO]   [commands.js:null:55]     4: lmgtfy.js loaded!
[24/10/2019 01:16:15.154] [INFO]   [commands.js:null:55]     5: roleinfo.js loaded!
[24/10/2019 01:16:15.155] [INFO]   [commands.js:null:55]     6: serverinfo.js loaded!
[24/10/2019 01:16:15.156] [INFO]   [commands.js:null:55]     7: whois.js loaded!
[24/10/2019 01:16:15.157] [INFO]   [commands.js:null:52]     loading 18 commands in out/commands/Moderation/
[24/10/2019 01:16:15.158] [INFO]   [commands.js:null:55]     1: ban.js loaded!
[24/10/2019 01:16:15.159] [INFO]   [commands.js:null:55]     2: bans.js loaded!
[24/10/2019 01:16:15.160] [INFO]   [commands.js:null:55]     3: case.js loaded!
[24/10/2019 01:16:15.162] [INFO]   [commands.js:null:55]     4: casedelete.js loaded!
[24/10/2019 01:16:15.163] [INFO]   [commands.js:null:55]     5: kick.js loaded!
[24/10/2019 01:16:15.166] [INFO]   [commands.js:null:55]     6: lock.js loaded!
[24/10/2019 01:16:15.169] [INFO]   [commands.js:null:55]     7: locks.js loaded!
[24/10/2019 01:16:15.171] [INFO]   [commands.js:null:55]     8: mute.js loaded!
[24/10/2019 01:16:15.172] [INFO]   [commands.js:null:55]     9: mutes.js loaded!
[24/10/2019 01:16:15.173] [INFO]   [commands.js:null:55]     10: purge.js loaded!
[24/10/2019 01:16:15.174] [INFO]   [commands.js:null:55]     11: reason.js loaded!
[24/10/2019 01:16:15.176] [INFO]   [commands.js:null:55]     12: say.js loaded!
[24/10/2019 01:16:15.177] [INFO]   [commands.js:null:55]     13: softban.js loaded!
[24/10/2019 01:16:15.179] [INFO]   [commands.js:null:55]     14: unban.js loaded!
[24/10/2019 01:16:15.180] [INFO]   [commands.js:null:55]     15: unlock.js loaded!
[24/10/2019 01:16:15.181] [INFO]   [commands.js:null:55]     16: unmute.js loaded!
[24/10/2019 01:16:15.185] [INFO]   [commands.js:null:55]     17: warn.js loaded!
[24/10/2019 01:16:15.186] [INFO]   [commands.js:null:55]     18: warnings.js loaded!
[24/10/2019 01:16:15.203] [LOG]    [database.js:null:28]     connected to /main database
[24/10/2019 01:16:15.219] [INFO]   [database.js:null:50]     cleaning database every 600000ms
[24/10/2019 01:16:15.220] [LOG]    [mStats.js:null:30]       connected to /mStats database
[24/10/2019 01:16:15.235] [LOG]    [logger.js:null:29]       logger connected to /main database
[24/10/2019 01:16:15.236] [LOG]    [database.js:null:58]     connected to /settings database
[24/10/2019 01:16:15.237] [INFO]   [database.js:null:66]     updating global cache every 10000ms
[24/10/2019 01:16:15.243] [LOG]    [youtube.js:null:156]     connected to /webhooks database
[24/10/2019 01:16:15.244] [LOG]    [pActions.js:null:28]     pActions connected to /main database
[24/10/2019 01:16:15.245] [LOG]    [caseLogger.js:null:26]    caseLogger connected to /main database
[24/10/2019 01:16:15.248] [INFO]   [mStats.js:init:79]       Resolved 0 days in hourly collection.
[24/10/2019 01:16:15.259] [INFO]   [mStats.js:init:99]       Using existing hour document
[24/10/2019 01:16:17.542] [INFO]   [index.js:null:119]       Adding 0 guilds and removing 0 guilds
[24/10/2019 01:16:17.543] [LOG]    [index.js:null:127]       I'm ready!
```

If it doesn't work, check if you did everything correctly or ask in the BulletBot Discord server for help. If it did work, congratulations, you just set up your BulletBot dev environment. Now you can code and test your ideas.

## Build Docs

If you want to build the documentation with TypeDoc, create a directory called `docs` in the project directory, then run the following command in the `BulletBot` repo directory:

```
typedoc --out ../docs\ ./src/ --tsconfig ./tsconfig.json --mode file --name BulletBot --readme ./README.md --media ./media/
```

Note:

* You will have to have TypeDoc installed (refer to step 2)
* You will need to rebuild the documentation every time you want to update it to the new source