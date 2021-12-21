
### Music that will play at regular pitch and 2 volume in the morning and play at 0.5 pitch at night in the overworld

```
"minecraft:music.game": {
      "conditionDay": {
        "forceSwitchOut": true,
        "randUntilNextSong": 12000,
        "priority": 0,
        "volume": 2,
        "dimension": "minecraft:overworld",
        "timeOfDay": {
          "number": 0,
          "number2": 12543,
          "compareWith": "between"
        },
        "dimension": "minecraft:overworld"
      
      },
      "conditionNight": {
        "forceSwitchOut": true,
        "pitch": 0.5,
        "volume": 2,
        "randUntilNextSong": 12000,
        "priority": 0,
        "timeOfDay": {
          "number": 12541,
          "number2":23992,
          "compareWith": "between"
        },
        "dimension": "minecraft:overworld"
      }
    },

```