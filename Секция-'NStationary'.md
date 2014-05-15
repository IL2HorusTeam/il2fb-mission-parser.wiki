***
## NStationary

Данная секция описывает параметры всей неподвижной, стационарной техники.

***
_Пример описания параметров секции "NStationary" в файле *.mis:_
```
[NStationary]
     0_Static vehicles.artillery.Artillery$SdKfz251 2 31333.62 90757.91 600.29 0.0 0 1 1
     1_Static vehicles.planes.Plane$I_16TYPE24 2 134146.89 88005.43 336.92 0.0 de 2 1.0 I-16type24_G1_RoW3.bmp 1
     2_Static ships.Ship$G5 1 83759.05 115021.15 360.00 0.0 60 3 1.4
```
Количество и значения параметров для разных категорий стационарных объектов может отличаться. Разберем отдельно каждый из приведенных примеров.
```
0_Static vehicles.artillery.Artillery$SdKfz251 2 31333.62 90757.91 600.29 0.0 0 1 1
```
* _'0_Static'_ - Уникальный идентификатор стационарного объекта, присваиваемый ему в момент установки объекта на карту в полном редакторе; 
* _'vehicles.artillery.Artillery$SdKfz251'_ - Параметр, описывающий тип стационарного объекта(_стационарная артиллерия_) и его программный код (_SdKfz251_);
* _'2'_ - Цвет армии(красный или синий);
* _'31333.62'_ - Координата объекта по оси X;
* _'90757.91'_ - Координата объекта по оси Y;
* _'600.29'_ -
* _'0.0'_ - 
* _'0'_ -
* _'1'_ -
* _'1'_ -
 
_Результат работы парсера секции "NStationary"_
```
dict{
    'statics': [
        {
            'army': 'blue',
            'code': '0_Static',
            'code_name': 'SdKfz251',
            'is_spotter': True,
            'pos': {
                'x': 31333.62,
                'y': 90757.91,
            },
            'rotation_angle': 600.29,
            'range': 0,
            'skill': 'average',
        },
        {
            'air_force': 'luftwaffe',
            'allows_spawning': True,
            'army': 'blue',
            'skin': 'I-16type24_G1_RoW3.bmp',
            'code': '1_Static',
            'code_name': 'I_16TYPE24',
            'markings': True,
            'pos': {
                'x': 134146.89,
                'y': 88005.43,
            },
            'rotation_angle': 336.92,
            'restorable': True,
        },
        {
            'army': 'red',
            'code': '2_Static',
            'code_name': 'G5',
            'recharge_time': 1.4,
            'pos': {
                'x': 83759.05,
                'y': 115021.15,
            },
            'rotation_angle': 360.00,
            'skill': 'ace',
            'timeout': 60
        },
    ],
}
```