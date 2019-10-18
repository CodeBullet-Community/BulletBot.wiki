In this white paper, we will being touching on some things that might have already been explained either in the README or on the other pages on the wiki. But we will also be going into a much greater depth in how different things in the bot work. This page is ideally directed toward who either want to get a better understanding on how BulletBot works and how it was put together, and those who most likely might want to make their own changes to BulletBot.

# Master Installer and Sub-Installers

## How does BulletBot run

BulletBot has two main methods of being ran.

### Method 1

The first method involves executing `<command>`

### Method 2

Method 2

## ....

# BulletBot Modules and Code

## Commands Module

This module loads and manages all commands. It's main class is located at [`src/commands.ts`](../blob/master/src/commands.ts). Commands are stored in two different variables. One is a single array of all commands and the other is a object structured with subcategories (`strucObject`). The subcategory names in the strucObject are all lowercase and there is a property named `_categoryName` which holds the unmodified name of the subcategory.

### Commands File Structure

The Commands module imports the commands based on their location in the [`commands`](../blob/master/src/commands) directory. If they are in a subdirectory, they will be loaded into a subcategory of the subdirectories name. Because of this, the file location and subdirectory names are important. The actual name of the file holding the command isn't important, as the module takes the name specified in the command object.

# Filters Module

The Filters module is build up like the Commands Module.
