***
Секция "Сhiefs" описывает объекты полного редактора следующих категорий: бронетехника, транспорт, корабли, поезда. Для всех категорий объектов, кроме кораблей значения параметров одинаковы. Категория "корабли" имеет несколько дополнительных параметров.

Секция "Num_Chief_Road" описывает маршруты подвижных объектов, описанных в секции "Сhiefs". Для каждого объекта секции "Сhiefs" создается отдельная "Num_Chief_Road", где Num это порядковый номер объекта. 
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
**_Все категории объектов секции "Chiefs" имеют по три общих параметра_**

Описание первых трех параметров на примере строки:
```
0_Chief Armor.1-BT7 2
```
* Первый параметр **0_Chief** - Код объекта. Содержит имя Chief с префиксом в виде порядкового номера, выданного полным редактором во время установки его на карту;
* Второй параметр **Armor.1-BT7** - Параметр, содержащий в себе принадлежность объекта к той или иной категории(в данном случае Armor - бронетехника) и непосредственно имя самого объекта(1-BT7);
* Третий параметр **2** - Указывает принадлежность объекта к армии. Может принимать значения: 1-Red и 2-Blue.

Категория "корабли"(3_Chief) содержит еще 3 дополнительных параметра:
 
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