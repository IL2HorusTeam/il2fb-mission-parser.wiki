***
**Description**

***
**_The format of the description in the mission file:_**
```
[WEATHER]
  WindDirection 120.0
  WindSpeed 3.0
  Gust 0
  Turbulence 0
```
***
**_Description of the parameters:_**
* **WindDirection** - Wind direction
* **WindSpeed** - Wind speed
* **Gust** - Wind gusts
* **Turbulence** - Turbulence

***
**_The result of the evaluation section:_**
```
dict{
    'weather': {
        'wind': {
            'direction': 120.0,
            'speed': 3.0,
        },
        'gust': 'none',
        'turbulence': 'none',
    },
}
```