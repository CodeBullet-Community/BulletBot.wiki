# BulletBot Development Setup
This guide will walk you through the steps to set up BulletBot manually and and in a way the will create a proper development environment, allowing you to code, make changes, or add to BulletBot

# Prerequisites/Setup

These prerequisites are mainly only for making it possible to do development on BulletBot. It will have you set things up so that you will be able to immediatly run everything when the time comes. Though it will make it so that you are ready for when you want to compile, run, and test BulletBot, the prerquisites will not have you compile BulletBot...

## Additional Applications/Software

There are a few pieces of software/commands/etc., that will be needed for everything to work.
* git
  * Installation command: `sudo apt install git`
* Node.js
  * To install Node.js, you can either [download and install](https://nodejs.org/en/download/) straight from their site, or you can [download and install via a package manager](https://nodejs.org/en/download/package-manager/)
* npm
  * npm usually installs onto the system when Node.js is installed. Though if you'd like more info, you can always visit [here](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm) for more info.
* MongoDB
  * MongoDB can be installed using [this guide](https://docs.mongodb.com/manual/installation/)

## Downloading BulletBot

For the purpouse of this guide, we will need to download the source code of BulletBot, meaning we need it straight from the BulletBot git repoistory using this command: `git clone https://github.com/Jet132/BulletBot/`

## Database configuration

The bot relies on MongoDB databases to function. The following steps should be taken in order to ensure that it is compatible with the bot:
 - Place the following document in a new ‘settings’ database under the settings collection. These will be the overall settings for your bot. An example can be found in the [readme](../blob/master/README.md). The fields are rather evident and hence feel free change them to your wildest imaginations (within reason).
 - A valid `bot-config.json` file in the `src/` and `out/` directories (the latter is normally populated by `tsc`). This file describes how the bot will connect to discord and the DB among others. An example can, again, be found in the [readme](../blob/master/README.md).

# Ready To Start Programming

At this point, everything needed to start programming on BulletBot is setup. In all actuallity, all you needed to do to start programming on BulletBot, was to download BulletBot. But the rest of the stuff above, makes it much easier down the road when you are ready to start actually testing BulletBot.

# Getting Everything Ready To Do A Test Run Of BulletBot

This will tell you the last little bit of stuff you need to do in order to finish and test BulletBot. This is left for last due to much of it needing the coding/programming of BulletBot to be done. Once you have done doing the coding for BulletBot, you will perform this stuff.

## Execution/Compilation:

Enter the folder containing the git repository.
First we must run ```npm i``` to install the required packages for the bot to function. After this has completed install the typescript compiler globally: ```npm i -g typescript```
Running `tsc` will attempt to compile the typescript code immediately after execution and every single time a file is changed whilst it is ‘watch[ing]’ the directory. To disable this you must set `watch: true` to false in [`tsconfig.json`](../blob/master/tsconfig.json)—the file which dictates how the compiler functions.  To then run the bot you can simply run ```node``` in the project’s root directory. Ensure you have filled out all necessary information including bot keys and access to an *online* database or the bot will not start. I personally recommend `nodemon` which will chain the typescript auto compilation (changes to typescript files —> changes in JavaScript output) and nodemon’s (JavaScript change —> restart and execute the new code) to provide a direct link between typescript editing and bot actions. However this wholly depends on your workflow.

## Compiling documentation

Install typedoc with
```bash
npm i -g typedoc
```
and then run
```bash
typedoc --out [path to output folder] ./src/ --tsconfig ./tsconfig.json --mode file --name BulletBot --readme ./README.md --media ./media/
```

### understanding where everything is:
A detailed description can be found at [<to be inserted>]()