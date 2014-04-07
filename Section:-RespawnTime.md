***
**Respawn time objects in seconds.**

***
**_The format of the description in the mission file:_**
```
[RespawnTime]
  Bigship 1800
  Ship 1800
  Aeroanchored 1800
  Artillery 1800
  Searchlight 1800
```
***
**_Description of the parameters:_**
* **Bigship** - Respawn time big ships
* **Ship** - Raspawn time small ships
* **Aeroanchored** - Respawn time balloon
* **Artillery** - Respawn time artillery
* **Searchlight** - Respawn time searchlight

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