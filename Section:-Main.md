***
**The set of key parameters of the mission.**
***
**_The format of the description in the mission file:_**
```
[MAIN]
  MAP Moscow/sload.ini
  TIME 11.75
  TIMECONSTANT 1
  WEAPONSCONSTANT 1
  CloudType 1
  CloudHeight 1500.0
  player fiLLv24fi00
  army 1
  playerNum 0
```
***
**_Description of the parameters:_**
* **MAP** - Map, which will be held mission.
* **TIME** - The time of day on the map during mission start.
* **TIMECONSTANT** - Fixed time of day.
* **WEAPONSCONSTANT** - Fixed type of weapons.
* **CloudType** - Weather conditions during the mission.
* **CloudHeight** - The lower bound of clouds.
* **player** - The option that describes the configuration of the aircraft or flight player. Used in the offline mode
* **army** - The color of the army(red or blue). Used in the offline mode
* **playerNum** - Parameter is only used in the online mode and contains the sequence number of the aircraft in the chain on which the player will undergo the company;

***

**_The result of the evaluation section:_**
```
dict{
    'loader': 'Moscow/sload.ini',
    'time': {
        'value': datetime.time(11, 45),
        'is_fixed': True,
    },
    'fixed_loadout': True,
    'weather_type': 'good',
    'clouds_height': 1500,
    'player': {
        'army': 'red',
        'regiment': "fiLLv24fi00",
        'number': 0,
    },
}
```