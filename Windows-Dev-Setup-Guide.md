# Introduction

This guide will help you set up the BulletBot on your Windows PC so you can code and test new features. It will also of course show you how to compile the bot which, if you want to have a dev release, can be helpful.

# Getting Started

1. First, you will have to install the required software to compile and run the bot. BulletBot runs on Node.js and uses a MongoDB cluster to work. Download and install both via the links below:
    - Node.js: https://nodejs.org/en/download/ (newest version, MSI, x64)
    - MongoDB: https://www.mongodb.com/download-center/community (newest version, MSI, x64)

2. Now that you have Node.js you will also have to install TypeScript to be able to compile `.ts` files to `.js` files. Additionally, if you want you can download TypeDoc to build the source documentation. Open a terminal and type following commands:
    - install [TypeScript](https://www.npmjs.com/package/typescript): `npm install -g typescript`
    - install [TypeDoc](https://www.npmjs.com/package/typedoc) (optional): `npm install -g typedoc`

3. After everything is installed, it's time to start putting files in. A recommended folder structure in your project folder would be the following:

        .
        ├── database (location of MongoDB cluster)
        ├── BulletBot (repo location)
        └── docs (location of docs build by TypeDoc)

Note: The rest of this guide will assume you have this folder structure.

4. Clone the repo into the BulletBot directory by moving the working directory to the base and executing `git clone https://github.com/Jet132/BulletBot.git` for the master branch or `git clone -b dev --single-branch https://github.com/Jet132/BulletBot.git` for the dev branch. This will create the BulletBot folder with the selected branch in it.