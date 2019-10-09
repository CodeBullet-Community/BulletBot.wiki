# BulletBot Development Setup

## Linux:

### Prerequisites

The following commands are required: `git`, `node` and `npm` with a MongoDB installation which can be sourced from either your distribution’s repositories or cloning the source directly from their upstream repositories provided by their respective maintainers (unrecommended).

### Database configuration

The bot relies on MongoDB databases to function. The following steps should be taken in order to ensure that it is compatible with the bot:
 - Place the following document in a new ‘settings’ database under the settings collection. These will be the overall settings for your bot. An example can be found in the [readme](../../blob/master/README.md). The fields are rather evident and hence feel free change them to your wildest imaginations (within reason).
 - A valid `bot-config.json` file in the `src/` and `out/` directories (the latter is normally populated by `tsc`). This file describes how the bot will connect to discord and the DB among others. An example can, again, be found in the [readme](../../blob/master/README.md).

### Execution:

Enter the folder containing the git repository.
First we must run ```npm i``` to install the required packages for the bot to function. After this has completed install the typescript compiler globally: ```npm i -g typescript```
Running `tsc` will attempt to compile the typescript code immediately after execution and every single time a file is changed whilst it is ‘watch[ing]’ the directory. To disable this you must set `watch: true` to false in [`tsconfig.json`](../../blob/master/tsconfig.json)—the file which dictates how the compiler functions.  To then run the bot you can simply run ```node``` in the project’s root directory. Ensure you have filled out all necessary information including bot keys and access to an *online* database or the bot will not start. I personally recommend `nodemon` which will chain the typescript auto compilation (changes to typescript files —> changes in JavaScript output) and nodemon’s (JavaScript change —> restart and execute the new code) to provide a direct link between typescript editing and bot actions. However this wholly depends on your workflow.

### Compiling documentation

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