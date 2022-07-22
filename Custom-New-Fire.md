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

## min_health

## process (mandatory)

## range (mandatory)

## cooldown (mandatory)

## target_limit