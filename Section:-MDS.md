***
**Параметры сетевой игры в режиме "дуэль" с участием подвижных объектов под управлением компьютера.**

***
**_Описание параметров секции "MDS" в файле *.mis:_**
```
[MDS]
  MDS_Radar_SetRadarToAdvanceMode 1
  MDS_Radar_RefreshInterval 0
  MDS_Radar_DisableVectoring 0
  MDS_Radar_EnableTowerCommunications 1
  MDS_Radar_ShipsAsRadar 0
  MDS_Radar_ShipRadar_MaxRange 100
  MDS_Radar_ShipRadar_MinHeight 100
  MDS_Radar_ShipRadar_MaxHeight 5000
  MDS_Radar_ShipSmallRadar_MaxRange 25
  MDS_Radar_ShipSmallRadar_MinHeight 0
  MDS_Radar_ShipSmallRadar_MaxHeight 2000
  MDS_Radar_ScoutsAsRadar 0
  MDS_Radar_ScoutRadar_MaxRange 2
  MDS_Radar_ScoutRadar_DeltaHeight 1500
  MDS_Radar_HideUnpopulatedAirstripsFromMinimap 0
  MDS_Radar_ScoutGroundObjects_Alpha 5
  MDS_Radar_ScoutCompleteRecon 0
  MDS_Misc_DisableAIRadioChatter 0
  MDS_Misc_DespawnAIPlanesAfterLanding 1
  MDS_Misc_HidePlayersCountOnHomeBase 0
  MDS_Misc_BombsCat1_CratersVisibilityMultiplier 1.0
  MDS_Misc_BombsCat2_CratersVisibilityMultiplier 1.0
  MDS_Misc_BombsCat3_CratersVisibilityMultiplier 1.0
```
***
**_Description of the parameters:_**
* **MDS_Radar_SetRadarToAdvanceMode** - _Разведка, расширенный режим_: если эта опция включена, то все объекты разведчики будут показывать только те самолеты, которые находятся внутри их зоны обнаружения по радиусу и по высоте. Параметры радиуса обнаружения устанавливаются для каждой Базы индивидуально, на вкладке "Разведка Базы". Если функция не задействована, то сторона пользователя сможет видеть маркеры объектов так далеко, на сколько позволяет хотя бы один установленный (действующий) радар; 

* **MDS_Radar_RefreshInterval** - _Время обновления_: сообщает игре, как быстро будут обновляться на карте обнаруженные позиции врага. Эта функция работает независимо от включенного или выключенного режима "_Разведка, расширенный режим_";

* **MDS_Radar_DisableVectoring** - _Отключить наведение на цель или базу_: отключает в меню радиокоманд запрос у диспетчера наземной службы на следующие команды: "Вектор на базу" и "Вектор на цель". Функция может моделировать сценарии раннего периода войны, когда свои самолеты не могли отслеживаться посредством радара, Y-Verfahren, и т.д. Функция также работает в одиночных миссиях и в сетевом режиме "Кооператив". _Установка параметра_: Полный редактор -> Настройки -> Разное;

* **MDS_Radar_EnableTowerCommunications** - _Включить диспетчеров на аэродромах_: включает коммуникационное меню радиокоманд (по умолчанию клавиша Tab). _Установка параметра_: Полный редактор -> Настройки -> Разное;
 
* **MDS_Radar_ShipsAsRadar** - _Корабли обнаруживают воздушного противника_: корабли могут обнаруживать вражеские самолеты собственными радарами. Корабли разделяются на две группы. "Большие Корабли", которые оснащены мощными радарами дальнего диапазона обнаружения и "Малые Корабли", которые оснащены менее мощными радарами малого диапазона обнаружения. Если необходимо использовать только большие суда в качестве кораблей разведки, то установите все параметры малых кораблей на "0". Если разведчики – только малые корабли, то необходимо ставить ВСЕ параметры больших кораблей на "0". 

    _Примечание_: 
 
    * "Большие Корабли", которые оснащены мощными радарами дальнего диапазона обнаружения: Все авианосцы, все линкоры и все крейсера. 
    * "Малые Корабли", которые оснащены менее мощными радарами малого диапазона обнаружения: Все эсминцы.
 
* **MDS_Radar_ShipRadar_MaxRange** - Максимальная дальность обнаружения воздушной цели большими кораблями;

* **MDS_Radar_ShipRadar_MinHeight** - Минимальная высота обнаружения воздушной  цели большими кораблями;

* **MDS_Radar_ShipRadar_MaxHeight** - Максимальная высота обнаружения воздушной  цели большими кораблями;

* **MDS_Radar_ShipSmallRadar_MaxRange** - Максимальная дальность обнаружения воздушной цели малыми кораблями;

* **MDS_Radar_ShipSmallRadar_MinHeight** - Минимальная высота обнаружения воздушной  цели малыми кораблями;

* **MDS_Radar_ShipSmallRadar_MaxHeight** - Максимальная высота обнаружения воздушной  цели малыми кораблями;

* **MDS_Radar_ScoutsAsRadar** - 
***
**_The result of the evaluation section:_**
```
dict{
    'respawn_time': {
        'ship': {
            'big': 1800,
            'small': 1800,
        },
        'balloon': 1800,
        'artillery': 1800,
        'searchlight': 1800,
    },
}
```