### The file structure mission descriptions and the parsing of the parameters contained in it.
***

**MAIN - The set of key parameters of the mission.**

***
Section can contain the following settings:
* _MAP_ - Map, which will be held mission.
* _TIME_ - The time of day on the map during mission start.
* _TIMECONSTANT_ - Fixed time of day.
* _WEAPONSCONSTANT_ - Fixed type of weapons.
* _CloudType_ - Weather conditions during the mission.
* _CloudHeight_ - The lower bound of clouds.
* _player_ - The option that describes the configuration of the aircraft or flight player. Used in the offline mode
* _army_ - The color of the army(red or blue). Used in the offline mode
* _playerNum_ - Unknown option.

***
**SEASON - Date mission.**

***
Section can contain the following settings:
* **Year** - Year mission
* **Month** - Month mission
* **Day** - Day mission

Return format: datetime.date(Year, Month, Day)