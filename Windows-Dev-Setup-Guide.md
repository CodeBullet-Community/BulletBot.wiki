# Introduction

This guide will help you set up the BulletBot on your Windows PC so you can code and test new features. It will also of course show you how to compile the bot which, if you want to have a dev release, can be helpful.

# Getting Started

## 1. Installing MongoDB And Node.js

First, you will have to install the required software to compile and run the bot. BulletBot runs on Node.js and uses a MongoDB cluster to work. Download and install both via the links below:
- Node.js: https://nodejs.org/en/download/ (newest version, MSI, x64)
- MongoDB: https://www.mongodb.com/download-center/community (newest version, MSI, x64) (installing MongoDB Compass recommended)

## 2. Install Node.js Global Packages

Now that you have Node.js you will also have to install TypeScript to be able to compile `.ts` files to `.js` files. Additionally, if you want you can download TypeDoc to build the source documentation. Open a terminal and type following commands:
    - install [TypeScript](https://www.npmjs.com/package/typescript): `npm install -g typescript`
    - install [TypeDoc](https://www.npmjs.com/package/typedoc) (optional): `npm install -g typedoc`

## 3. Setup Project Directory

After everything is installed it's time to start putting in the files.

### 3.1 Folder Structure

A recommended folder structure in your project folder would be the following:

```
.
├── database (location of MongoDB cluster)
├── BulletBot (repo location)
└── docs (location of docs build by TypeDoc)
```

Note: The rest of this guide will assume you have this folder structure.

### 3.2 Cloning The Repo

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

### 4.1 Starting The Cluster

Create the `database` directory and start the MongoDB cluster using `mongod --port [port] --dbpath [absolute path to database dir]`. If it can't find the command you will have to manually add it to PATH. The cluster is ready when it prints out `[initandlisten] waiting for connections` (might not be the last line it prints out). Don't kill the process as this would kill the cluster.
