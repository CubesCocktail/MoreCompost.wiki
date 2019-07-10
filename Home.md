MoreCompost is a plugin that allows you to define custom drops and custom items to compost, and give these new features to player in form of permissions. It permits the use of hoppers to put compostables in composters and to take out the drops. It's even possible to redefine custom compostables.

# Getting Started

## Install the plugin

To install the plugin you just need to place the jar downloaded from the [spigot page](idk) in the plugins folder of your server. After that you just need to restart the server and you are ready to go.

## Commands

MoreCompost provides few but useful commands:

 * `/mc help` prints the help message.
 * `/mc reload` reloads configuration files.
 * `/mc inspect` shows the owner of the composter you are looking at.
 * `/mc drops`opens drops menu
 * `/mc compostables` opens compostables menu

### Drops

## What are drops

Drops are the objects that are dropped when a composter is full.
You can define drop tables to be associated to a permission, this permission will be morecompost.drops.[id], where id is the name you want to give to the drop table. Each drop table has a priority, that determines the hierarchy of the permissions, a minimum and a maximum number of rolls and a list of drops. Each drop is associated to a weight, that determines the chance that the drop will be dropped.

## Modify composter drops

To modify composter drops you need to edit the drops.yml file that will be created after the first execution of the plugin. The correct way to do it is described in [this page](drops.yml).
You can edit drops by typing /mc drops, in the menu that will be opened you will be able to modify every drop.

### Compostables

## What are compostables

Compostables are the items that are put inside composters.
You can define compostable tables, that will be associated to permissions. The permissions will be morecompost.compostables.[id], where id is the name you want to give to the compostable table. Each compostable table has a priority, that determines the hierarchy of permissions. It also has a tag, replaceDefaultCompostables, that blocks the items that are usually put inside composters. Compostables tables also have a set of compostables. A compostable is determined by the material of the compostable(e.g. dirt or stone or whathever item), by a minimum and a maximum number of rolls and by a chance of success.

## Modify compostables

To modify compostables you need to edit the compostables.yml file that will be created after the first execution of the plugin. The correct way to do it is described in [this page](compostables.yml).
You can edit compostables by typing /mc compostables, in the menu that will be opened you will be able to modify every compostable.