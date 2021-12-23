Before you start you gotta have a properly configured [resource pack](https://minecraft.fandom.com/wiki/Resource_Pack#Sounds) and [sounds.json](https://minecraft.fandom.com/wiki/Sounds.json)

***

### Each condition only has 2 required variables
**randUntilNextSong** Number which determines how many ticks it will take to play the next song [0,valueGiven]

**priority** Number which determines the weight of this condition

### The rest of the variables are as follows if a variable isn't present it won't affect the rest of the conditions:

**playOnMenu** Bool that determines whether the music plays on the menu or not (defaults to false)

**dimension** String identifier which determines which dimension the music should play in

**biome** String identifier which determines which biome the music should play in

**biomeCategory** String which determines which biome category the music should play in

**structure** String identifier which determines which structure the music should play in

**isInWater** Bool for if the player is in the water or not

**hasSkyAccess** Bool that checks if the player has sky access

**gamemode** String that checks the gamemode the player is in ("creative","survival","spectator","adventure")

**precipitation** String that checks the current precipitation ("rain","snow","none")

**blocks** String Array of block identifiers

**entities** String Array of entity identifiers

**playOnDragon** Bool that checks if there is a current bossbar includes a dragon bossfight (that's how vanilla handles dragon music xd)

**playOnCredits** Bool that checks if the music should play on the credits screen




**x**,**y**,**z** The players x,y,z custom number format (explained below)

**timeOfDay** The dimensions time of day custom number format

**temp** The current temperature of the block the player is in custom number format




### custom number format
4 Possibilities all self-explanatory 

when the value is more than (number)

```
{
"compareWith":"moreThan"
"number":(number)

}
```

When the value is less than (number)

```
{
"compareWith":"lessThan"
"number":(number)

}
```

When value equals (number)

```
{
"compareWith":"equals"
"number":(number)

}
```

When the value is between (number2) and (number)

```
{
"compareWith":"between"
"number":(number)
"number2":(number2)
}
```