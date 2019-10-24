# BulletBot Development Setup

This guide will help you set up BulletBot manually on a Linux based distribution so you can code and test new features. It will also of course show you how to compile the bot which, if you want to have a dev release, can be helpful.

# Gettings Started

## 1. Installing MongoDB And Node.js

First, you will have to install the required software to compile and run the bot. BulletBot runs on Node.js and uses a MongoDB cluster to work. Download and install both via the links below:

* Two options to download and install Node.js
  * Source code or a pre-built installer: https://nodejs.org/en/download/ (newest version, MSI, x64)
  * Download and install via a package manager: https://nodejs.org/en/download/package-manager/
* Two options to download and install MongoDB:
  * Download from install center: https://www.mongodb.com/download-center/community/ (newest version, MSI, x64) (installing MongoDB Compass recommended)
  * Download and install guide: https://docs.mongodb.com/manual/administration/install-on-linux/

## 2. Install Node.js Global Packages

Now that you have Node.js you will also have to install TypeScript to be able to compile `.ts` files to `.js` files. Additionally, if you want you can download TypeDoc to build the source documentation. Open a terminal and type following commands:

* Install [TypeScript](https://www.npmjs.com/package/typescript): `npm install -g typescript`
* Install [TypeDoc](https://www.npmjs.com/package/typedoc) (optional): `npm install -g typedoc`

## 3. Setup Project Directory

After everything is installed it's time to start putting in the files.

### 3.1. Folder Structure

A recommended folder structure in your project folder would be the following:

`.` = "Current directory"

```
.
├── bulletbot
│   ├── docs
│   ├── out
... ...
```

Note: The rest of this guide will assume you have this folder structure.

### 3.2. Cloning The Repo

Clone the repo into the BulletBot directory by moving the working directory to the base and executing

```
git clone https://github.com/Jet132/BulletBot.git
```

for the master branch or

```
git clone -b dev --single-branch https://github.com/Jet132/BulletBot.git
```

for the dev branch. This will create the BulletBot folder with the selected branch in it.

## 4. Setting Up The MongoDB Cluster

In this guide, the cluster is set up without any authentication or replication. The version running on the server does have those two things and it is also highly recommended for anyone running the bot on a server, so keep this in mind while developing.

### 4.1. Starting The Cluster

Create the `database` directory and start the MongoDB cluster using

```
mongod --port [port] --dbpath [absolute path to database dir]` (default port 27017)
```

If it can't find the command you will have to manually add it to PATH. The cluster is ready when it prints out `[initandlisten] waiting for connections` (might not be the last line it prints out). Don't kill the process as this would kill the cluster.

### 4.2. Inserting Settings Document

BulletBot needs a settings document in the database to work. The difference between the `bot-config.json` and this document is that the settings in here can be changed while it's running and doesn't require a restart.

1. Open mongo shell: `mongo --port [port]` (default port 27017)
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

## 5. Add Bot Config

Additionally to the settings document the bot has, as mentioned above, a `bot-config.json`. Put the following template into `BulletBot/out/bot-config.json`:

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

Note:

- The Google API key and callback is only required when you want to use webhooks
- `bugForm` and `suggestionForm` are only required when you want to log bugs and suggestions and are google forms.

## 6. Run Bot

### 6.1. Compile TypeScript Code

Before running the bot you first need to compile the TypeScript code into js code. To do this open a new terminal and move into the `BulletBot` directory. Then do `tsc` and just let it run. This will start the compiler in watch mode, which means it will automatically compile changes in the TypeScript code.

### 6.2. Running BulletBot

Now after all this setup you can finally run BulletBot by doing `node out/index.js` in the `BulletBot` directory. You should see your bot getting only and having a `I'm ready!` presence. The logs should look similar to this:

```
systemd[1]: Started A service to start BulletBot after a crash or system reboot.
node[16415]: [24/10/2019 00:04:32.630] [LOG]    [catcher.js:null:21]      catcher listening to port 8000
node[16415]: [24/10/2019 00:04:32.632] [INFO]   [commands.js:null:52]     loading 4 commands in /home/bulletbot/out/commands/
node[16415]: [24/10/2019 00:04:32.633] [INFO]   [commands.js:null:55]     1: help.js loaded!
node[16415]: [24/10/2019 00:04:32.634] [INFO]   [commands.js:null:55]     2: info.js loaded!
node[16415]: [24/10/2019 00:04:32.635] [INFO]   [commands.js:null:55]     3: ping.js loaded!
node[16415]: [24/10/2019 00:04:32.635] [INFO]   [commands.js:null:55]     4: status.js loaded!
node[16415]: [24/10/2019 00:04:32.636] [INFO]   [filters.js:null:54]      loading 1 filters in /home/bulletbot/out/filters/
node[16415]: [24/10/2019 00:04:32.637] [INFO]   [filters.js:null:57]      1: kappa.js loaded!
node[16415]: [24/10/2019 00:04:32.638] [INFO]   [commands.js:null:52]     loading 2 commands in /home/bulletbot/out/commands/Fun/
node[16415]: [24/10/2019 00:04:32.639] [INFO]   [commands.js:null:55]     1: abc.js loaded!
node[16415]: [24/10/2019 00:04:32.640] [INFO]   [commands.js:null:55]     2: animal.js loaded!
node[16415]: [24/10/2019 00:04:32.640] [INFO]   [commands.js:null:52]     loading 9 commands in /home/bulletbot/out/commands/Management/
node[16415]: [24/10/2019 00:04:32.641] [INFO]   [commands.js:null:55]     1: admin.js loaded!
node[16415]: [24/10/2019 00:04:32.642] [INFO]   [commands.js:null:55]     2: commands.js loaded!
node[16415]: [24/10/2019 00:04:32.643] [INFO]   [commands.js:null:55]     3: filters.js loaded!
node[16415]: [24/10/2019 00:04:32.643] [INFO]   [commands.js:null:55]     4: immune.js loaded!
node[16415]: [24/10/2019 00:04:32.644] [INFO]   [commands.js:null:55]     5: log.js loaded!
node[16415]: [24/10/2019 00:04:32.645] [INFO]   [commands.js:null:55]     6: megalog.js loaded!
node[16415]: [24/10/2019 00:04:32.646] [INFO]   [commands.js:null:55]     7: mod.js loaded!
node[16415]: [24/10/2019 00:04:32.646] [INFO]   [commands.js:null:55]     8: prefix.js loaded!
node[16415]: [24/10/2019 00:04:32.652] [INFO]   [commands.js:null:55]     9: youtube.js loaded!
node[16415]: [24/10/2019 00:04:32.652] [INFO]   [commands.js:null:52]     loading 7 commands in /home/bulletbot/out/commands/Misc/
node[16415]: [24/10/2019 00:04:32.656] [INFO]   [commands.js:null:55]     1: botsuggest.js loaded!
node[16415]: [24/10/2019 00:04:32.657] [INFO]   [commands.js:null:55]     2: bug.js loaded!
node[16415]: [24/10/2019 00:04:32.659] [INFO]   [commands.js:null:55]     3: channelinfo.js loaded!
node[16415]: [24/10/2019 00:04:32.660] [INFO]   [commands.js:null:55]     4: lmgtfy.js loaded!
node[16415]: [24/10/2019 00:04:32.661] [INFO]   [commands.js:null:55]     5: roleinfo.js loaded!
node[16415]: [24/10/2019 00:04:32.662] [INFO]   [commands.js:null:55]     6: serverinfo.js loaded!
node[16415]: [24/10/2019 00:04:32.663] [INFO]   [commands.js:null:55]     7: whois.js loaded!
node[16415]: [24/10/2019 00:04:32.663] [INFO]   [commands.js:null:52]     loading 18 commands in /home/bulletbot/out/commands/Moderation/
node[16415]: [24/10/2019 00:04:32.664] [INFO]   [commands.js:null:55]     1: ban.js loaded!
node[16415]: [24/10/2019 00:04:32.665] [INFO]   [commands.js:null:55]     2: bans.js loaded!
node[16415]: [24/10/2019 00:04:32.666] [INFO]   [commands.js:null:55]     3: case.js loaded!
node[16415]: [24/10/2019 00:04:32.667] [INFO]   [commands.js:null:55]     4: casedelete.js loaded!
node[16415]: [24/10/2019 00:04:32.668] [INFO]   [commands.js:null:55]     5: kick.js loaded!
node[16415]: [24/10/2019 00:04:32.669] [INFO]   [commands.js:null:55]     6: lock.js loaded!
node[16415]: [24/10/2019 00:04:32.670] [INFO]   [commands.js:null:55]     7: locks.js loaded!
node[16415]: [24/10/2019 00:04:32.670] [INFO]   [commands.js:null:55]     8: mute.js loaded!
node[16415]: [24/10/2019 00:04:32.671] [INFO]   [commands.js:null:55]     9: mutes.js loaded!
node[16415]: [24/10/2019 00:04:32.672] [INFO]   [commands.js:null:55]     10: purge.js loaded!
node[16415]: [24/10/2019 00:04:32.673] [INFO]   [commands.js:null:55]     11: reason.js loaded!
node[16415]: [24/10/2019 00:04:32.673] [INFO]   [commands.js:null:55]     12: say.js loaded!
node[16415]: [24/10/2019 00:04:32.674] [INFO]   [commands.js:null:55]     13: softban.js loaded!
node[16415]: [24/10/2019 00:04:32.675] [INFO]   [commands.js:null:55]     14: unban.js loaded!
node[16415]: [24/10/2019 00:04:32.676] [INFO]   [commands.js:null:55]     15: unlock.js loaded!
node[16415]: [24/10/2019 00:04:32.676] [INFO]   [commands.js:null:55]     16: unmute.js loaded!
node[16415]: [24/10/2019 00:04:32.677] [INFO]   [commands.js:null:55]     17: warn.js loaded!
node[16415]: [24/10/2019 00:04:32.678] [INFO]   [commands.js:null:55]     18: warnings.js loaded!
node[16415]: [24/10/2019 00:04:32.695] [LOG]    [mStats.js:null:30]       connected to /mStats database
node[16415]: [24/10/2019 00:04:32.719] [LOG]    [database.js:null:28]     connected to /main database
node[16415]: [24/10/2019 00:04:32.724] [INFO]   [database.js:null:50]     cleaning database every 600000ms
node[16415]: [24/10/2019 00:04:32.725] [LOG]    [database.js:null:58]     connected to /settings database
node[16415]: [24/10/2019 00:04:32.727] [INFO]   [database.js:null:66]     updating global cache every 10000ms
node[16415]: [24/10/2019 00:04:32.732] [LOG]    [logger.js:null:29]       logger connected to /main database
node[16415]: [24/10/2019 00:04:32.734] [LOG]    [youtube.js:null:156]     connected to /webhooks database
node[16415]: [24/10/2019 00:04:32.735] [LOG]    [pActions.js:null:28]     pActions connected to /main database
node[16415]: [24/10/2019 00:04:32.736] [LOG]    [caseLogger.js:null:26]    caseLogger connected to /main database
node[16415]: [24/10/2019 00:04:32.739] [INFO]   [mStats.js:init:79]       Resolved 0 days in hourly collection.
node[16415]: [24/10/2019 00:04:32.751] [INFO]   [mStats.js:init:99]       Using existing hour document
node[16415]: [24/10/2019 00:04:34.990] [INFO]   [index.js:null:119]       Adding 0 guilds and removing 0 guilds
node[16415]: [24/10/2019 00:04:34.991] [LOG]    [index.js:null:127]       I'm ready!
```

If it doesn't work check if you did everything correctly or ask in the discord server for help. If it did work the congratulations you just set up your dev environment for BulletBot. Now you can code your ideas away.

## Build docs

If you want to build the documentation with TypeDoc run the following command in the `BulletBot` directory.

```
typedoc --out ..\docs\ .\src\ --tsconfig .\tsconfig.json --mode file --name BulletBot --readme .\README.md --media .\media\
```

Note:

- You will have to have TypeDoc installed (look in 2)
- You will need to rebuild the documentation every time you want to update it to the new source


# -------------------------------------------------------------



## Execution/Compilation:

Enter the folder containing the git repository.
First we must run ```npm i``` to install the required packages for the bot to function. After this has completed install the typescript compiler globally: ```npm i -g typescript```
Running `tsc` will attempt to compile the typescript code immediately after execution and every single time a file is changed whilst it is ‘watch[ing]’ the directory. To disable this you must set `watch: true` to false in [`tsconfig.json`](../blob/master/tsconfig.json)—the file which dictates how the compiler functions.  To then run the bot you can simply run ```node``` in the project’s root directory. Ensure you have filled out all necessary information including bot keys and access to an *online* database or the bot will not start. I personally recommend `nodemon` which will chain the typescript auto compilation (changes to typescript files —> changes in JavaScript output) and nodemon’s (JavaScript change —> restart and execute the new code) to provide a direct link between typescript editing and bot actions. However this wholly depends on your workflow.