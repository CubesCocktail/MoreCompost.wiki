compostables.yml is a YAML configuration file that defines custom compostables, which are items that can be put inside composters, which have custom values of chance of success and number of rolls.
You can even implement a custom default tier, in which you can override default minecraft compostables using the parameter replaceDefaultCompostables: true and add your new ones.
The permissions for compostables is morecompost.compostables.[key] where key is the key of the configuration section.
The order of permission is based on priority, a parameters that will be set for each compostable table, tables with no set priority will be ordered by the order in the configuration file.
In the following section is presented an example of compostables.yml

### Example of compostables.yml

```
tier2:
  replaceDefaultCompostables: true
  priority: 1
  compostables:
    '1':
      material: diamond
      minRolls: 1
      maxRolls: 3
      chance: 0.8
    '2':
      material: iron_ingot
      minRolls:1
      maxRolls: 2
      chance: 0.3
tier1:
  priority: 2
  compostables:
    '1':
      material: dirt
      minRolls: 1
      maxRolls: 3
      chance: 0.2
default:
  compostables:
    '1':
      material: dirt
      chance: 0.1
```
Note that the permission for tier2 is morecompost.compostables.tier2, while the permission for tier1 is morecompost.compostables.tier1.

### Parameters of compostables.yml

* *[key]:ConnfigurationSection* is the key of the permission
    * *replaceDefaultCompostables:boolean* whether default compostables should be added to the compostable or not
    * *priority:int* priority of this compostable, the less it is, the more is important
    * *compostables:ConfigurationSection* section of compostables
      * *[id]:ConfigurationSection* section of a compostable
        * *minRolls:int* minimum number of rolls
        * *maxRolls:int* maximum number of rolls
        * *chance:double* chance to increase a level of the composter
        * *material:enum* material of the compostable
        * *forcedDropTableId:String* id of the drop table used if a composter is entirely filled by this compostable
