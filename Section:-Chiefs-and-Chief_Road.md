***
**Секция Chiefs описывает объекты полного редактора следующих категорий: бронетехника, транспорт, корабли, поезда. Значение параметров для всех категорий одинаковы.**

**Секция "Chief_Road" описывает маршруты подвижных объектов полного редактора следующих категорий. Практически для всех категорий объектов значение некоторых параметров меняется.**
***
**_Пример описания маршрутов в файле *.mis:_**
```
[0_Chief_Road]
  MAP Kuban/load.ini
  TIME 12.0
  TIMECONSTANT 1
  WEAPONSCONSTANT 1
  CloudType 6
  CloudHeight 1000.0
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
* **playerNum** - Unknown option.

***

**_The result of the evaluation section:_**
```
dict{
    'loader': 'Moscow/sload.ini',
    'time': datetime.time(11, 45),
    'fixed_time': True,
    'fixed_weapon': True,
    'weather_type': 'clear',
    'clouds_height': 1500,
    'player_regiment': "fiLLv24fi00",
    'army': 'red',
    'player_num': '0',
}
```