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

The default value of `target_limit` is 2147483647. This is how many targets(ex. mobs, blocks, which depends on the fire type) it will check in each tick. The cache data of the check is save in the fire(ex. fire block, lantern block, lantern item). If another mob trigger the effect before it finishes its cache, the fire will ignore all the things(damage, min_health and cooldown) of this effect during the trigger calculation.