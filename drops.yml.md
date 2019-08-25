drops.yml is a YAML configuration file that contains informations about drops that will be drop by composters. To give a certain permission to a player you have to give the permission morecompost.drops.[key], where key is the name of the section that contains the desired drop.

The priority tag is used to define which permissions should be prioritized, if a player possesser more of one. If priority is not present, the drops will be listed based on which one is placed before others in drops.yml. I suggest to always add priority to avoid confusion. Default will always have the least priority

A full example of a correct drops.yml can be found here.

### drops.yml example

```
tier2:
  priority: 1
  minRolls: 2
  maxRolls: 3
  drops:
    '1':
      weight: 5
      type: item
      material: COCOA_BEANS
      maxCount: 10
      displayName: '&6Excrement'
      lore:
      - '&6A pile of &5feces'
      - '&2Bad smell'
    '2':
      weight: 1
      type: experience
      minAmount: 20
      maxAmount: 40
tier1:
  priority: 2
  drops:
    '1':
      weight: 1
      type: item
      material: DIRT
default:
  drops:
    '1':
      weight: 1
      type: item
      material: BONE_MEAL
      displayName: '&5Custom Bone Meal'
```

In this example, we define two tiers and a default droptable, if a player has both tiers only the first one will be used. 
The permission for the first section is morecompost.drops.tier2, while the permission for the second section is morecompost.drops.tier1. The permission morecompost.drops.default is set to true by default. The following section is a full description of the parameters of drops.yml.

### Parameters of drops.yml

* *[key]:ConnfigurationSection* is the key of the permission
  * *priority:int* priority of the droptable, the less it is, the more important it is, *can go from 1 to 1000000*
  * *minRolls:int* minimum number of rolls, *default 1*
  * *maxRolls:int* maximum number of rolls, *default 1*
  * *drops:ConfigurationSection* section of the drops to add
    * *[id]:ConfigurationSection* section of a drop
      * *weight:int* weight of the probability that will drop will be chosen, *default 1*
      * *type:enum* type of the drop, *default item*, available: *item, experience, head*
      * *material:enum* material type of the item to be dropped, *default DIRT*, *used by: item*
      * *minCount:int* minimum count of items that will be dropped, *default 1*, *used by: item, head*
      * *maxCount:int* maximum count of items that will be dropped, *default 1*, *used by: item, head*
      * *displayName:String* display name of the material, *used by: item, head*
      * *lore:List<String>* list of string of the lore, *used by: item, head*
      * *minAmount:int* minimum amount of experience that will be dropped, *default 5*, *used by: experience*
      * *maxAmount:int* maximum amount of experience that will be dropped, *default 5*, *used by: experience*
      * *texture:String* texture value of the head that will be dropped, *default [this one](https://minecraft-heads.com/custom-heads/decoration/1682-poop)*, *used by: head*
  