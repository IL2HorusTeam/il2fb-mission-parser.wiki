***
Секция "Сhiefs" описывает объекты полного редактора следующих категорий: бронетехника, транспорт, корабли, поезда. Значения параметров для всех категорий одинаковы.

Секция "Num_Chief_Road" описывает маршруты подвижных объектов, описанных в секции "Сhiefs". Для каждого объекта секции "Сhiefs" создается отдельная "Num_Chief_Road", где Num_Chief это имя описываемого объекта. Практически для всех категорий объектов значение некоторых параметров меняется, внешне оставаясь такими же.
***
**_Пример описания объектов секции "Сhiefs" файле *.mis:_**
```
[Chiefs]
  0_Chief Armor.1-BT7 2
  1_Chief Vehicles.GAZ67 1
  2_Chief Trains.USSR_FuelTrain/AA 1
  3_Chief Ships.G5 1 0 2 1.0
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