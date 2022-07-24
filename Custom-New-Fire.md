First, you should create a new folder `firewood_fire_effects` under your namespace folder (for modpack makers, it can be firewood). the following is a example:

![image](https://user-images.githubusercontent.com/12635058/180244777-79aaf646-79ba-4de7-b52e-9adb92b1feee.png)

Then, you should create a json file for each new fire type you want, or make a empty json file to cover and remove exist fire type. 

# Common things in the Json File

```JSON
{
  "type": "smelter",
  "sub_type": "smelter",
  "color": "0xc2ccd0",
  "damage": 0.5,
  "min_health": 1.0,
  "process": 8,
  "range": 2,
  "cooldown": 10,
  "target_limit": 5
}
```

## type (mandatory)

This decides what effects can offer by the java code, and you can check the [default effects](https://github.com/DSLM/Firewood/tree/master/src/main/resources/data/firewood/firewood_fire_effects) to see what you want.

## sub_type (mandatory)

This is the unique id for the effects with the same type, and same sub types will make one of them be covered.

## color (mandatory)

This is the color of the fire, "0x" is not necessary, which just represents hexadecimal number. the last 6 digits are the RGB value in hexadecimal format.

## damage (mandatory)

The trigger mob of the fire will be hurt by the Fired Flesh effect, and when each time the effect hurt the mob, it will calculate the sum of all effects in this fire.

## min_health

The default value of `min_health` is the same with `damage`. When the mob try to trigger a fire, if its current health is less than the sum of all effects, then this mob will be hurt but get nothing.

## process (mandatory)

Each time a mob trigger the fire successfully will add 1 `process` to the fire effect. When the current processes is equal or larger than the fire effect required, the effect will actually become effective.

## range (mandatory)

The range is the radius of the fire effect. You can also write `[x, y, z]` to define different length in different direction. `0` or `[0,0,0]` include 1 block, `1` or `[1,1,1]` include 3*3=27 blocks...

Specially, `-1` or `[-1,-1,-1]` to declare the effect only influence the trigger mob.

## cooldown (mandatory)

The trigger mob of the fire will get the Fired Flesh effect, and during this period, the mob cannot trigger any other fire effects. In other words, the Fired Flesh effect is the cooldown period for the fire effects, and its length is the sum of all effects in this fire.

## target_limit

The default value of `target_limit` is `2147483647`. This is how many targets(ex. mobs, blocks, which depends on the fire type) it will check in each tick. The cache data of the check is save in the fire(ex. fire block, lantern block, lantern item). If another mob trigger the effect before it finishes its cache, the fire will ignore all the things(damage, min_health and cooldown) of this effect during the trigger calculation.

# Potion Type

```JSON
{
  "type": "potion",
  "sub_type": "potion",
  "color": "0x000000",
  "damage": 0.1,
  "process": 1,
  "range": -1,
  "blacklist": false,
  "list": ["minecraft:water"],
  "color_mixed": 0.5,
  "effect_multi": 0.5,
  "to_enemy": true
}
```

## blacklist
The default value is `true`. This is a boolean value to define whether `list` is a blacklist.

## list
The default list is a empty list. This is the list of potion register names. It will only influence the creative tab and potion tinder recipe, if you add the banned potion by normal tinder recipe or NBT editor, it will still work.

## color_mixed
The default value is `0`. This is the ratio of fire effect color and potion color, `0` means 0% fire effect color and 100% potion color; `0.5` means 50% fire effect color and 50% potion color; `1` means 100% fire effect color and 0% potion color.

## effect_multi
The default value is `1`. The effects of instantaneous potions will be multiplied by this value, and the lengths of other potions will be multiplied by this value.

## to_enemy
The default value is `false`. If false, potion will actives on the targets; otherwise, potion will actives on the enemy that target mobs are attacking if the Fired Flesh effect still exists.

# Mob Effect Type

```JSON
  "type": "mob_effect",
  "sub_type": "judgement",
  "color": "0xc99298",
  "damage": 0.1,
  "process": 1,
  "range": -1,
  "cooldown": 200,
  "effects": [
  ],
  "effects_to_enemy": [
    {
      "Ambient": 0,
      "Amplifier": 0,
      "CurativeItems": [
        {
          "Count": 1,
          "id": "minecraft:milk_bucket"
        }
      ],
      "Duration": 4800,
      "ShowIcon": 1,
      "ShowParticles": 1,
      "forge:id": "minecraft:levitation"
    }
  ]
```

## effects
The default list is a empty list. This is the list of effects which will influence the mobs in the range. The following is a example of levitation effect and the key name explain everything.

```JSON
{
  "Ambient": 0,
  "Amplifier": 0,
  "CurativeItems": [
    {
      "Count": 1,
      "id": "minecraft:milk_bucket"
    }
  ],
  "Duration": 4800,
  "ShowIcon": true,
  "ShowParticles": true,
  "forge:id": "minecraft:levitation"
}
```

## effects_to_enemy
The default list is a empty list. This is the list of effects which will influence the enemy that target mobs are attacking if the Fired Flesh effect still exists. The following is a example of levitation effect and the key name explain everything.

```JSON
{
  "Ambient": 0,
  "Amplifier": 0,
  "CurativeItems": [
    {
      "Count": 1,
      "id": "minecraft:milk_bucket"
    }
  ],
  "Duration": 4800,
  "ShowIcon": true,
  "ShowParticles": true,
  "forge:id": "minecraft:levitation"
}
```

# Teleport Type

```JSON
{
  "type": "teleport",
  "sub_type": "teleport",
  "color": "0x336666",
  "damage": 1,
  "process": 1,
  "range": -1,
  "cooldown": 200,
  "dim_from_blacklist": true,
  "dim_from_list": [],
  "dim_to_blacklist": true,
  "dim_to_list": []
}
```

## dim_from_blacklist
The default value is `true`. This is a boolean value to define whether `dim_from_list` is a blacklist.

## dim_from_list
The default list is a empty list. This is the list of dimension register names. It will only work when the teleport effects are triggered and check whether the current dimension is legal, exclude the crafting step.

## dim_to_blacklist
The default value is `true`. This is a boolean value to define whether `dim_to_list` is a blacklist.

## dim_to_list
The default list is a empty list. This is the list of dimension register names. It will only work when the teleport effects are triggered and check whether the target dimension is legal, exclude the crafting step.

# Set Block Name Type

```JSON
{
  "type": "set_block_name",
  "sub_type": "rainbow",
  "color": "0x70f3ff",
  "damage": 0.1,
  "process": 1,
  "range": 2,
  "target_limit": 5,
  "cooldown": 10,
  "order": [
    ["green", "wool"],
    ["lime", "concrete"],
    "yellow",
    ["orange", ""],
    "red",
    "pink",
    "magenta",
    "purple",
    "blue",
    "cyan",
    "light_blue",
    "white",
    "light_gray",
    "gray",
    "black",
    "brown"
  ],
  "check_order": [
    10,
    12
  ]
}
```

## order

The default list is a empty list. This is the order that how fire transform blocks. If the element of the list is a single string, it will be conversed to a list with a single string at first and empty strings `""` in the rest part automatically. (_In other words, `order` is a list of lists of strings._)

For example, there is a green wool with register name `minecraft:green_wool`; the fire will try to replace `green` to `lime`, and `wool` to `concrete`; now we get a register name `minecraft:lime_concrete` and the fire will check whether the block with the name exists; if exists, it will replace to new block and try to keep the block states(safe); if there is a block entity, it will try to copy the data(unsafe, may make trouble).

For next line, it will replace `lime` to `yellow`, but it will never replace the second column, because it won't replace to or from empty strings `""`.

The next line of last line is the first line.

Because you cannot control each transform finely, you may want to add some blocks to the blacklist in config.

## check_order

The default list is a empty list. This list define which line of `order` list should be check first. In the following example, if we have a light blue wool with register name `minecraft:light_blue_wool` and without `check_order`, it will become `minecraft:light_gray_wool` rather than `minecraft:white_wool`; the `check_order` asks the fire to check line 2 (["light_blue"]) to line 3 (["white"]) first (NOTE: first line is line 0), then line 4 (["light_gray"]) to line 0 (["blue"]), and finally the rest parts.

```JSON
  "order": [
    "blue",
    "gray",
    "light_blue",
    "white",
    "light_gray"
  ],
  "check_order": [
    2,
    4
  ]
```
